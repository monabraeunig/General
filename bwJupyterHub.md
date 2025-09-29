# Creating a Custom JupyterHub Profile

Creating a custom Profile in JupyterHub is useful if you want to provide a preconfigured environment for a group project or a university course. This way, all the necessary dependencies are already set up, so participants/students do not need to install them on their local system. This is especially beneficial for block seminars, where there is little time for setup. A custom profile also provides an easy way to handle submissions and corrections if needed.

[Here](https://www.scc.kit.edu/dienste/bwjupyter.php) you can get to JupyterHub and set up your account.  

After logging into your JupyterHub account, go to `Profile Management` and click the `+` button. Then, choose a profile name, write a short description, and set an end date for the profile. 

Generally, every user has their own home directory, independent of the profile they are using. Documents saved in the home directory can be accessed using any profile. 

### Shared Directory, Submissions and Corrections
You can select to include a `Shared Directory`, where you can upload documents that everyone using the profile can access. Non-colaborators have read-only access to those documents. However, everyone can copy documents from the shared directory into their home directory to edit and run them. A shared directory is especially useful if you want to provide large datasets. These can be placed in the shared directory and loaded from the home directory. 
The upload limit is 10 GB. The profile owner and collaborators have read and write access.

Additionally, a `Submissions` and a `Corrections` directory can be included for each student.

### GPU
You can also enable GPU support for your Profile, which provides 48 GB of VRAM. For more information, see the [documentation](https://www.bwjupyter.de/65.php#ressourcen).

Without a GPU, each user gets 2 GB of personal data storage and 8 GB of RAM in the home directory.

### JupyterLab Environment

To customize your JupyterHub Profile, you can:

- Select a Docker image from an existing JupyterHub Profile (available in the drop-down menu)
- Create your own **custom Docker image**, which is recommended if you have specific dependencies

---
# Creating a Custom Docker image

The following section explains how to create a Docker image that is compatible with JupyterHub.

## Minimal Example Dockerfile

Below is a minimal example that you can customize to fit your needs:

```Dockerfile
FROM jupyter/base-notebook:latest

USER root
RUN apt-get update && apt-get install -y git

USER jovyan
RUN pip install --upgrade pip && \
    pip install torch torchvision torchaudio matplotlib pandas numpy scikit-learn

CMD ["start-notebook.sh"] 
```

--- 

## Dockerfile Structure for JupyterHub

### Base Image: `jupyter/base-notebook`

When creating a Docker image for **JupyterHub**, it is recommended to use the `jupyter/base-notebook` image as your base image.
 
> This base image includes:
> - A standard Python environment  
> - A pre-configured Jupyter Notebook server  
>   
> This is essential because **JupyterHub requires each Docker image to run a Jupyter Notebook server when spawned**.

### Switching to Root: `USER root`

The `USER root` command switches to the root user, which allows the installation of system-level packages.

### System Updates and Git Installation

First, the system is updated with `RUN apt-get update`, then `Git` is installed with `apt-get install -y git`.

>  Git is required to install some Python packages with pip, for example, when they are downloaded from GitHub or if version control is needed.

### Switching to Non-Root User: `USER jovyan`

`USER jovyan` is the default non-root user in the Jupyter Docker Stack. JupyterHub expects most tasks to be run as a non-root user. Avoid using root privileges unless absolutely necessary.

### Installing Dependencies:

Now you can install all the dependencies needed. In this example, `torch`, `torchvision`, `torchaudio`, `matplotlib`, `pandas`, `numpy`, and `scikit-learn` are installed using pip. 

> **Note:**
> All dependencies not included in your Docker image must be installed manually by each user in every new session. Therefore, it is recommended to include all necessary packages in the image.

### Start the Notebook Server: `CMD ["start-notebook.sh"]`

The `CMD ["start-notebook.sh"]` command runs automatically when the container is started.
`start-notebook.sh` is a script provided by the Jupyter Docker Stack that launches the Jupyter Notebook server. JupyterHub expects every Profile started with a Docker container to start the notebook server. 

---

## Uploading the Image

To use your Docker image in JupyterHub, it must be uploaded to your DockerHub account. Make sure the image is public and does not require credentials to access.

In JupyterHub, you can specify your image under `Provide a custom Docker image` like this:

``` your-dockerhub-username/your-docker-image:latest ```

---

## An advanced Dockerfile example

```Dockerfile
# Define the container registry to pull images from.
ARG REGISTRY=quay.io
# Define the image owner/namespace within the registry.
ARG OWNER=jupyter
# Define the base image using the registry and owner above.
# Resulting image = quay.io/jupyter/docker-stacks-foundation
ARG BASE_IMAGE=$REGISTRY/$OWNER/docker-stacks-foundation

FROM $BASE_IMAGE

# Use bash as the shell and return a failure if any command in the pipeline fails
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Change to the root user to install system-level packages
USER root

# Install system-level packages
RUN apt-get update --yes && \
    apt-get install --yes --no-install-recommends \
        fonts-liberation \
        pandoc \
        run-one \
        curl \
        git \
        build-essential \
        cmake \
        g++ \
        libblas-dev \
        liblapack-dev \
        python3-dev && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# Switch to the standard-notebook-user jovyan
USER ${NB_UID}

# Install Pixi for jovyan
RUN curl -fsSL https://pixi.sh/install.sh | bash
# Ajust PATH-variables
ENV PATH="/home/${NB_USER}/.pixi/bin:/home/${NB_USER}/dino_tutorial/.pixi/envs/default/bin:${PATH}"
ENV CPLUS_INCLUDE_PATH=/usr/include/python3.13:$CPLUS_INCLUDE_PATH

WORKDIR /home/${NB_USER}/dino_tutorial

# Copy pyproject.toml and pixi.lock 
COPY --chown=${NB_UID}:${NB_GID} pyproject.toml pixi.lock ./
# Install the dependencies with Pixi
RUN pixi install

# Copy everything from the current directory into the container
COPY --chown=${NB_UID}:${NB_GID} . .
COPY start-notebook.py start-notebook.sh start-singleuser.py start-singleuser.sh /usr/local/bin/

# Register Pixi env as a Jupyter kernel
# You can later select this kernel to run Python inside your Pixi environment
RUN pixi run python -m ipykernel install --user \
    --name dino_tutorial \
    --display-name "Python (dino_tutorial)"

# Make sure all files are owned by the standard-notebook-user
USER root
RUN fix-permissions /home/${NB_USER}

# Set standard jupyter port
USER ${NB_UID}
ENV JUPYTER_PORT=8888
EXPOSE $JUPYTER_PORT
# Start Jupyter Notebook
CMD ["start-notebook.py"]
```
---

### Pixi

Pixi is a packet manager similar to conda and mamba. Pixi simplifies the installation of dependencies. In a `.toml` file, you specify the dependencies and their versions. 

```toml
[project]
authors = [{name = "<yourname>", email = "<youremailaddress>"}]
# Name of the project
name = "dino_tutorial"
requires-python = ">= 3.11"
# Project version
version = "0.1.0"

[build-system]
# Hatchling is used to build the package
build-backend = "hatchling.build"
requires = ["hatchling"]

# Build your project
[tool.hatch.build.targets.wheel]
# This is where the Python source code is located
packages = ["src/dinotorch_lite"]

# Specify dependency resolution terms
[tool.pixi.workspace]
channels = ["conda-forge"]
platforms = ["linux-64"]

# Put all dependecies and their required versions
[tool.pixi.dependencies]
fenics = ">=2019.1.0,<2020"
pytorch = ">=2.7.1,<3"
jupyter = ">=1.1.1,<2"
jupyterlab = ">=4,<5"
jupyterhub = ">=5,<6"
notebook = ">=7.2.2,<8"
matplotlib = ">=3.10.5,<4"
scipy = ">=1.16.1,<2"
tqdm = "*"

# Python packages installed from a local paths
[tool.pixi.pypi-dependencies]
# Install dino_turorial from the currect directory
dino_tutorial = { path = ".", editable = true }
```

---

For additional information, see the [JupyterHub Documentation](https://www.bwjupyter.de/65.php)
