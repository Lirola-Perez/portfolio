# Portfolio Project Memory: 

## E2E Building Energy-Performance Machine Learning Project (PoC)

### Application: [Energy-Performance Machine Learning Project - v1.0.0](https://service-ui-193887933563.europe-west1.run.app/)

> Summary of the portfolio, from the beginning to the final first version. Its intention is to gather the process in detail describing the measures taken.

## First version memory: v1.0.0 - dated on `2026-11-25`

Initial public release of the Building Energy Simulation & Neural Network Surrogate Platform.

#### 1. Environment and Parametric Simulation Engine:

For this project, I used NixOS as my operating system. Declarative system configuration and atomic rollbacks make NixOS a natural local counterpart to Infrastructure as Code (IaC)—allowing dependencies, toolchains, and services to be modified cleanly without risking environment drift.

The first step in the repository was defining an isolated, reproducible development environment in `flake.nix`:

- **Pinned & Isolated Dependencies**: Instead of relying on host-level global packages, the flake pulls a pinned revision of nixpkgs (`nixos-unstable` locked via `flake.lock`) with `allowUnfree = true` for local tooling (such as VS Code).

- **Scientific, Web and ML Python Environment**: Python is not a program to be downloaded and ready to use (in NixOS reference system), such as others like `git` or `terraform`. For that reason, a dedicated Python 3.13 environment (`myPython`) bundles the data science and machine learning libraries (`tensorflow`, `pandas`, `numpy`, `scikit-learn`), backend stack (`sqlalchemy`, `supabase`), linting and testing (`ruff`, `pytest`) and web design support (`fastapi`,) overriding `mlxtend (doCheck = false)` to bypass upstream numerical test sensitivity during builds - that raised numerical misreadings avoiding to build properly the environment -

- **Custom `eppy` Packaging and EnergyPlus Integration inside Python Environment**: Because `eppy` *(the Python scripting interface for EnergyPlus `.idf` models)* was unavailable in `nixpkgs`, the flake uses `buildPythonPackage` and hatchling to build `eppy 0.5.68` from source fetched via `fetchPypi` *(verified with its SHA-256 source hash)*, bridging the Python environment with the EnergyPlus simulation setup. Its runtime dependencies are declared in `propagatedBuildInputs` so they are available whenever `eppy` is used.

- **Unified DevOps Shell and Python environment load**: Entering the shell (with `nix develop` in `devShells.x86_64-linux.default`) provides `terraform`, `google-cloud-sdk`, `kubernetes`, `pandoc`, and `texliveMedium` alongside a `shellHook` that bootstraps a local `.venv` with `--system-site-packages` — giving both, the shell session (via `source .venv/bin/activate`) and the IDE (Integrated Development Environment, such as VS Code) access to the `myPython` environment.

Those above points are the reason why the two steps for setting the work environment are:

- Running flake environment: `nix develop` command
- Entering the Python environment: `source .venv/bin/activate`

#### 2. Microservices Architecture and Orchestration

This project has evolved naturally from a more or less initial monolithic structure to a native micro-service one.

Microservice structure is the better fit for a scalable orchestrated cloud app. Ogirinally all parts of this project were designed as permanent running microservices, however as the `service_core`, `service_runner`, `service_postprocess` and training `neuronal_network` were called exclusively on the generation of the machine learning final model, there were no need to make them services and they changed as jobs (that means, they are called when new model is improved). That leaves only the web service as the only permanent running service in the project.

- **Containerized Services (`docker-compose.yaml`):** Decoupled the monolithic simulation script into dedicated, containerized microservices separated conveniently, Separation of Concerns (SoC):
  - **CREATION-PARAMETRIZATION**: **`service_core`**: Manages IDF configurations with built object-oriented `.idf` parsing, parametric variations (`idf_class.py`, `idf_parametric.py`), and REST/manager workflows.
  - **SIMULATION RUNS**:**`service_runner`**: Executes EnergyPlus batch simulations on demand.
  - **DATA PREPARATION**:**`service_postprocess`**: Extracts, cleans, and aggregates raw simulation outputs into structured datasets (`grabber.py`).
  - **MACHINE LEARNING TRAINING**: **`neuronal_network`**: Prepares features, scales inputs/outputs, trains Keras/Ridge surrogate models, and runs evaluation benchmarks.
  - **PUBLIC WEB SERVICE**:**`service_ui`**: Serves a FastAPI web interface and HTML templates for interacting with models and predictions.

- **Migration from local to cloud**

  In the `docker_compose.yaml` it is possible to see the postgres service. That was used initially as a backend service before migration of the backend to a web-based backend (`supabase`). Additionally, in that file it is possible to see the mounted volume (`common_storage`) that services initially locally as data storage (for written or created data).The data required included multi-story and orientation-varied building models (`MultiStory.idf`, `LBuilding-G000` through `G270`) alongside weather datasets (`Madrid.epw`, `Potsdam.epw`).

- **Orchestration**
  The orchestration was managed by docker containerization. Each service is defined by its corresponding `Dockerfile` with its own particularities. The main considerations are:
  - Related to **SIMULATION ENGINE: `EnergyPlus`**:
    - **in `service_core`**: for using the python package `eppy` (related to `EnergyPlus`), the identification of the extension `idf`'s and subsequent objects needs the file `Energy+.idd`. For this reason, that file should be downloaded from the repo.
    - **in `service_runner`**: as the principal task of this service is running simulations, the packed binaries of the program are downloaded and unpacked.
  - Related to **CONNECTIONS**:
    - There are two major needs for different services:
      - **Storage**: The definition of the environmental variable `BACKEND_STORAGE_CLOUD` in the Dockerfiles was defined as the migration from the local folder storage to cloud storage. This variable is the one used in code for switching between the `storage_client` types (local folder vs. `supabase` cloud service). The `storage_client` needs the url of the database and the password.
      >- *#Note: Google Cloud provides services for data administration (tables and storage capacity), however for this project `supabase` is used because it is free. The downside of this is the limited storage capacity of the free service*.
      - **database tables**: The client driver is set by `psycopg2` and `.connect(...)` with the postgres server locally or cloud (supabase). 
        - If it is **locally**, it connects (through `<LOCALHOST>:<PORT>` with credentials `<USER>` and `<PASSWORD>` to the running container (image built), 
        - if it is **cloud-based**, it connects with `supabase` already incorporated postgress service (using the credentials injected in the url: `<PASSWORD>@<POOLER_HOST>` and using Transport Layer Secuerity encryption protocol (TLS/SSL) connection `sslmode=require`)
       Again the definition of `BACKEND_STORAGE_CLOUD` in the Dockerfiles plays a role in the creation, read, write and update of the project tables. Locally, the tables are recorded in a postgresql service. That services are built as image by the `docker_compose.yml` file and is called in the file `postgres_connection.py`. In the cloud version, the client providing the data administration is the `supabase` service, as well as the storage capacity in this case.

      | Variable | Example Value / Structure | Purpose & Role | 
      | ----- | ----- | ----- | 
      | `DATABASE_URL` | `postgresql://postgres.<project_ref>:<PASSWORD>@<POOLER_HOST>:5432/postgres?sslmode=require` | Primary Domain Name System (DNS) used by `psycopg2.connect()`. Overrides fallback logic to direct queries to Supabase. | 
      | `DATABASE_PASSWORD` | `YourSupabaseDbPassword` | Dedicated database password configured in Supabase (distinct from login/dashboard password). | 
      | `SUPABASE_URL` | `https://<project_ref>.supabase.co` | REST/Storage base API URL for bucket interactions. | 
      | `SUPABASE_KEY` | `eyJhbGciOi...` | Anon/Service key for object storage and API authentication. |

      - **Containers <IP-Adresses:Ports>**: Docker containerization, by default, sets the containers as private (127.0.0.1 or localhost), unless they are set explicitly public. So, there is no need to specify the IP-addresses and Ports in the services `service_core`, `service_runner` and `service_postprocess` (`Expose` in Dockerfile is just informative). Additionally, these services in this project, actually, do not need connection because they are totally independent. The link between them is the database and storage. These services connect to the client (whether `postgresql` or `supabase`) and retrieve the current state of the data triggering their processes if needed. The only services that need to define the ports are the `postgressql` (port 5432 only private IP address) when it was used locally and the `ui_service` because it needs to redirect the HTTP protocols public (locally and later public) to the right container appy. The `Dockerfile` from the `ui_service` opens publicly the container (IP address `0.0.0.0` and in the port `8080` that later will be use by `supabase`)
  - Related to **SECURITY**:
    This is a very important part of every project. Measures have been taken for avoiding any leakage of information. Concretely they are:
    - **Code**:
      - **Data preparation and analysis**: Although it sounds trivial, first security measures start by preserving the integrity of the original data
        - In pure python:
          - Treating **tuples** as security measure to preserve data that should not change.
          - That can be achieved making **`.copy()`** of data before starting to manipulate it. (`.deepcopy()` method ensures pure isolation)
        - With packages: `numpy`, `pandas`:
          - Normally, they "duplicate" the data when doing operations with it by default (unless in-place methods are used, such as `.add_()`, that are not used in this project)
        - With package: `tensorflow`:
          - This package treats the tensors as inmutable natively, so there is no risk of accidental edition (unless it is defined explicitly as `tf.variable` in customized neuronal networks)
    - **Containerization**:
      - **creation of `.env` file**: Within other variables, `.env` file contains information about the `postgresql` and `supabase` clients, passwords and URLs.
      - **Environmental variables references**: Once the sensible variables are set in the `.env` file, if some other file needs them they are referenced to them, never hardcoded. This is case, for example, in the file `docker_compose.yaml` loading the `.env` file and then using references.
      - **Dockerfile user**: All containers are initialized with **user `<specific user name>`** instead of `root`. This measures limits the capacity of making any modification beyond the requires.
      - **Containers ports and addresses**: All containers are private (`127.0.0.1`) excpect the one needed to be exposed to public: `ui_service`.
    - **CI/CD process**:
      - **`.gitignore`**: the project was tracked by Git on GitHub in my private profile. `.gitignore` was set, first thing, to avoid pushing any sensible data (or unnecessary files). The file with the variables `.env` is included in the list.
      - **Pipeline**: as security measure a pipeline was set for checking the containers and building their images:
        - **GitHub secrets**: to avoid sensible information in the configuration of the building process, I have used the `secrets` feature in GitHub when triggering the `Actions`. So, I passed part of the environmental variables written in `.env` (URL for postgres database and `supabase` and corresponding passwords, such cloud token)
        >#Note: **`secrets.GITHUB_TOKEN`** variable is created automaticly at each workflow run, for that reason, it does not appear in the secrets vault in actions.
        >#Note: GitHub offers an extense feature measure to detect dependencies and sensible information exposure. That could, eventually, be added and completement the security good practices.
        - **Jobs: testing and pushing**: (`.github/workflows/ci.yaml`): 
          - Configured automated `pytest` test suites
          - `ruff` linting/formatting enforcement
          - multi-architecture container builds tagged by branch, commit `SHA`
          - `SemVer` releases pushed to GitHub Container Registry (`ghcr.io`).
    - **Cloud deployment: `terraform`**:
      - Considering the orchestration as the whole process till public production, final step in `terraform` contemplates also security measures. In this object I have opted to manage the secrets through variables (no vaults or third party administration). Three files are essential:
        - **`variables.tf` file**: This is the file for defining the variables used for terraforming. The sensitive variables are declared as a reference names, type of variables,and most importantly, setting `sensitive = true` and without default values. These declared sensitive variables will be called in `secrets.tf` file.
        - **`terraform.tfvars` file**: In this file all sensible environmental variables (related to infrastructure, clients, passwords ...) are explicitly written. THIS file must be excluded from CI/CD, so it should be **included in `.gitignore` (`*.tfvars`)**
        - **`secrets.tf` file**: Every sensible variable that should be kept private to public, should be managed by a `resource "google_secret_manager_secret"`. Then, assigning the variable (in `variable.tf`) to the secret and finally, granting the artifact access to the secret with `resource "google_secret_manager_secret_iam_member"` (Identity and Access Management IAM). This file sets also the resource `ghcr_secret` that will grant access to the github password `PAT` (Personal Access Token, saved conveniently in GitHub Secrets) thought `ghcr_secret_version`. That is used for load the credentials to grant access to the artifacts atomatic created in repository `ghcr.io` (generated by the github pipeline).
        - **`main.tf` file**: those sensible environmental variables will be loaded as `value_source {secret_key_ref {...}}`.
      - **Containers in cloud**: `Google Cloud` injects explicitly bound environment variables and `Secret Manager` secrets (that should be introduced manually in `Secret Manager` in Google Cloud or declared properly as secrets in `terraform`), into each Cloud Run container at startup (runtime). This procedure is very similar to GitHub Action procedure, with the difference that the secrets declared in GitHub are injected in building, testing or deploying not runtime.
       
    | Scope | Location | Primary Purpose |
    | :--- | :--- | :--- |
    | **Local Container Runtime** | `.env` file | Read directly by `docker-compose.yml` during local runs. |
    | **Cloud Service Runtime** | Cloud Dashboard / Secret Manager | Injected directly into production containers/serverless functions. |
    | **CI/CD Pipeline** | GitHub Repository / Actions Secrets | Used by automated test runners, linter checks, and image build tasks. |

    #### 3. Microservices: two main tasks.

    The micro-services/jobs are separated and can be run independiently. However, there are two major independent tasks: 
    1.  **Model training task** (jobs):
      This task corresponds to the four-steps process

        ```
        service_core --> service_runner --> service_postprocess --> neuronal_network
        ```

        This above sequence can be summarized: first creating the objects, second running simulations, third preparing results for neuronal network and, finally, training the model. Ultimate final result of this process is the trained neuronal network specialized in energy performance.
        The four-step process communicates between them in the sense that one service needs the result from another if we want to get the expected result, however they are independent. For example, if a user set the `service_postprocess` without new data from the `service_runner`, then it will not trigger the postprocess because the task was already done before. 
        >**DISCLAMER**: technically, this task is done that should be triggered once (jobs). Thea are not conceived as services right now. However, the whole project is created thinking on scalability, for this reason, they are called *"services"*. In the future, the improvement could be done in a way that the users could add their own EnergyPlus files and they could trigger the training process via interface.

    1.  **Model prediction task** (service):
        This corresponds to the service `service_ui`. The user uses the interface for performing predictions using the already trained model. It does not need to trigger that process again, since the model is already trained. 
        >#Only if there is a new set of data bundle or a re-training is needed, the model training four-steps process should be done again for generating the new improved trained model.

    #### 4. Microservices: detailed description.

    - **COMMON FILES**: There are common files that are repeated in these services:
      -  `Dockerfile`: main file for building the containers. There are set the framework environment, the updates, the working folders, dependencies and running initial commands. It sets also if the container will be public.
      -  `backend_linker.py`: This file is created specific for the backend cloud service `supabase`. It creates a Client class with the direction and credentials and its methods. That is the reason why it is repeated in several services: it is needed for linking with the backend, load, retrieve and update.
      -  `postgres_connection.py`: While the `backend_linker.py` was meant to create the link with the backend, this file `postgres_connection.py` connect with the database. It writes, loads and updates the tables recording the process. This is key for the program because the database stage is the link for triggering the jobs.

    ##### 4.1. service_core

    ```text
    Porfolio/
      ├── .github/
      ├── project/
      |   ├── service_core/             # Job: Starting classes and procedure
          ...   ├── backend_linker.py     # Connection with backend
                ├── idf_class.py          # Definition of clases
                ├── manager.py            # Methods from idf-class
                ├── main.py               # Service master code
                ├── testing.py            # Test for integrity (in pipeline)
                ├── Dockerfile            # Container constructor
                └── requirements.txt      # Container dependencies list
    ```

    - The `idf_class.py` contains the creation of the IDF object needed for later customization and parametrization. The `eppy` package is loaded on that purpose. There are three fundamental things needed in that package: weather file, `IDF` object and `Energy+.idd` file program from `EnergyPlus`.
    - The `manager.py` calls the idf-class and contains all the methods related to the IDF class, such as load it, selections, substitutions, parametrization. Additionally, it generates/saves the new edited IDF file adapted for uniformity in outputs and fitted for simulation.
    - The `main.py` calls the idf-manager and places the client type (local or cloud-supabase) for loading and reading files as well as storing the parametrized generated files.


    ##### 4.2. service_runner

    ```text
    Porfolio/
      ├── .github/
      ├── project/
      |   ├── service_core/               # Job: Starting classes and procedure
          ├── service_runner/             # Job: Runner engine EPlus
          ...   ├── backend_linker.py       # Connection with backend
                ├── runner.py               # EnergyPlus runner code
                ├── main.py                 # Service master code
                ├── postgres_connection.py  # Database connection
                ├── Dockerfile              # Container constructor
                └── requirements.txt        # Container dependencies list
    ```

    - the `runner.py` define the runner-class identifying the current client (local or cloud supabase). As the other jobs, it has to connect with the database to grab the situation (`Pending`) of the parametrized registered IDF files generated from the `service_core` job. If the database has `Pending` idf files, then grabs them, and the corresponding weather files, and saves them in a temporary folder (cache). This temporary folder allows to write the needed files for loading the run and, later the output files results that would be selected to be uploaded.
    - the `main.py` is the master file that initializes the client (load or cloud) and the runner.


    ##### 4.3. service_postprocess

    ```text
    Porfolio/
      ├── .github/
      ├── project/
      |   ├── service_core/               # Job: Starting classes and procedure
          ├── service_runner/             # Job: Runner engine EPlus
          ├── service_postprocess/        # Job: Simulation data retriever and editor
          ...   ├── backend_linker.py       # Connection with backend
                ├── grabber.py              # Simulation output data retriever
                ├── main.py                 # Service master code
                ├── postgres_connection.py  # Database connection
                ├── Dockerfile              # Container constructor
                └── requirements.txt        # Container dependencies list
    ```

    - The `grabber.py` file has the task of connecting with the database (defined the corresponding client) and grabbing the `Completed` simulation runs registered in the table. If some simulation run is completed, then it search for the results, loads them and start to configure them for fitting the criteria needed for the neuronal network.
    - The `main.py` is the master file that the client (load and cloud) and the postprocess data worker.

    ##### 4.4. neuronal_network

    ```text
    Porfolio/
      ├── .github/
      ├── project/
      |   ├── service_core/               # Job: Starting classes and procedure
          ├── service_runner/             # Job: Runner engine EPlus
          ├── service_postprocess/        # Job: Simulation data retriever and editor
          ├── neuronal_network/           # Job: Machine learning & modeling service
          ...   ├── backend_linker.py       # Connection with backend
                ├── core.py                 # Neuronal network definition
                ├── main.py                 # Neuronal trainer and final model
                ├── testing.py              # Analyser helper
                ├── Dockerfile              # Container constructor
                └── requirements.txt        # Container dependencies list
    ```

    - the `core.py` file defines the class characteristics from the neuronal network and the auxiliary methods needed to complete its purpose.
    - The `main.py` file procedes stepwise two major tasks: 
      - first one is the preparation of the data just about to enter the neuronal network.
      - Second one consists on calling the neuronal network and feeding it with the data.
    - The `testing.py` file is an auxiliary file only activated when analysing the training procedure and result before the final model is valid.

    ##### 4.5. service_ui

    ```text
    Porfolio/
      ├── .github/
      ├── project/
      |   ├── service_core/               # Job: Starting classes and procedure
          ├── service_runner/             # Job: Runner engine EPlus
          ├── service_postprocess/        # Job: Simulation data retriever and editor
          ├── neuronal_network/           # Job: Machine learning & modeling service
          ├── service_ui/                 # Micro-service: FastAPI user interface & frontend 
          ...   ├── templates/              # Connection with backend
                |     └── index.html        # Basic html web ui
                ├── backend_linker.py       # Connection with backend
                ├── main.py                 # Triggers and wrapped methods
                ├── Dockerfile              # Container constructor
                └── requirements.txt        # Container dependencies list
    ```

    - The `templates/index.html` Defines the web UI layout, CSS styling, dropdowns, and input fields. When the user clicks the prediction button, it sends the input data over HTTP (as form data or JSON) to the `@app.post(...)` endpoint in `FastAPI`.
    - The `main.py` initializes the database/Supabase client (local or cloud) and creates the `FastAPI` app (`@app`) to expose REST endpoints:
      - `@app.get("/")`: wrapps in the root the function `root` that gives the html template as result, consequently rendering the webpage.
      - `@app.post(...)`: wrapps in the root the function `calculate_prediction`, that receives the submitted inputs. Then, it uses a class `PredictionInput` that validates the structured data from the user interface (commonly JSON request bodies) using `BaseModel` from the `pydantic` module. The fields are read by FastAPI `Form()` allowing mapping them for operations and generating the result. That result is sent to the client as HTTP response.
      >NOTE ABOUT **`async`**: Using async def for non-blocking I/O so the server can handle other requests while awaiting external calls (If regular `def` is used (or offload heavy work) then I/O are blockedg/CPU-bound tasks in order to avoid blocking FastAPI's event loop.

