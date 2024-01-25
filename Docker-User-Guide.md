# Overview

To ensure cross-platform and cross-team consistency in software versions and environments used for analyses, repositories created from this template rely on the use of Docker containers for executing analysis tasks. This page provides resources on building and using Docker images within the template repository structure. The following are some topic areas covered:
* Brief overview of Docker.
* Constructing Dockerfiles that can run [Jupyter Lab](https://jupyter.org/) on your laptop or from an AWS EC2 instance.
* Constructing Dockerfiles for containers that have a fixed version of R, R packages, and Python packages. Without some of the specific syntax mentioned in this guide, _**software versions can unintentionally change if containers are built at varying timepoints from the same Dockerfile.**_
* Building Docker images for the [x86-64](https://en.wikipedia.org/wiki/X86-64) CPU architecture that can also be run with Mac OS laptops that use [ARM64](https://en.wikipedia.org/wiki/AArch64) architecture.
* Starting a Docker container with the repository directory structure mounted for reading and writing.
* Starting a Docker container that can utilize pre-configured AWS credentials on the host machine.
* Code linting Python and R scripts with the `code_linter` Docker container.

## What is Docker?

Docker is a software platform for containers, more technically known as [operating-system level virtualization](https://en.wikipedia.org/wiki/Container_(virtualization)). Containers are virtual environments that run like other processes on a host system. They are similar to virtual machines but more lightweight and less demanding on host system CPU and memory resources. _**A container houses all the software and library dependencies needed to run a specific application, software, or script.**_

### Benefits of containers
* **Flexible:** Everything from simple scripts to elaborate applications can be containerized.
* **Lightweight:** Containers use and share host resources without incorporating demanding intermediary resource management layers between the container and the host.
* **Interchangeable:** Applications built on containers can be upgraded and updated on-the-fly.
* **Portable:** You can build container images locally, deploy them to the cloud, and run them on any computer that has Docker installed regardless of the host operating system. 
* **Scalable:** Multiple copies of a Docker container can be created quickly and used simultaneously.
* **Stackable:** Docker containers can be used together as interacting entities to form a composite application or software.

### Terminology: image vs. container

This guide will use the terms _image_ and _container_ extensively. As defined in the Docker documentation:
>A container is launched by running an image. An image is an executable package that includes everything needed to run an application--the code, a runtime, libraries, environment variables, and configuration files.
>
>A container is a runtime instance of an image--what the image becomes in memory when executed.

For more information about Docker, see the [Docker User Guide](https://github.com/RTIInternational/biocloud_docker_tools/wiki/Docker-User-Guide) within the non-enterprise RTI GitHub account. Note that the linked guide also includes information on using Docker containers in a framework that extends beyond the structure of this template repository. The information below will be more pertinent for using Docker containers within the template repository framework.

---
## Constructing Dockerfiles

<details>

<summary>Expand for section details</summary><br />

Dockerfiles are version controlled within the repository under `src/docker/*` with each Docker image having its own subdirectory. Dockerfiles used within the template repository structure are designed with analysis modularization in mind. In other words, analyses are broken down into smaller tasks that each use their own Docker image. For example, you may have a different Docker container for executing a WDL RNA-seq read mapping workflow, running quality control, statistical testing for differential gene expresison, and conducting gene set enrichment analysis. Although usually not strictly necessary, it can simplify Dockerfile building and manuscript development to use consistent software versions across Docker images for a repository (e.g., using the same version of R across images). It is also recommended to create a separate git branch for each Dockerfile that can be merged back into the main development branch after the Docker image is successfully built.

The general Docker image development process from within a repo is:

1. Checkout a new git repo branch called `docker_<docker_image_name>` that branches from the base development branch.
1. Create a Docker image directory at `src/docker/<docker_image_name>`.
1. Identify all the software needed for your analysis that will go into the Docker image.
1. Create a Dockerfile at `src/docker/<docker_image_name>/Dockerfile` that incorporates your software requirements.
1. Use `docker build` or `docker buildx build` to create a Docker image from the Dockerfile.
1. Verify that all software was installed and can be loaded successfully.
1. Push Docker image to DockerHub.
1. Update `src/docker/README.md` with details on your Docker image and software of note.
1. Commit and push Dockerfile and README changes.
1. Submit a pull request to merge the Docker git repo branch back into the base development branch.

### Dockerfile location

Each Docker image you plan to build should get its own subdirectory within `src/docker/` that contains the Dockerfile for the image. For example, a Docker image for differential expression analysis named `dge_analysis` would have the subdirectory `src/docker/dge_analysis`. Dockerfiles should always be named `Dockerfile`, so this organization scheme prevents name conflicts.

### Including JupyterLab and Python

When literate programming is needed for an analysis, having JupyterLab as part of a Docker image can be useful. For those that use RStudio and R Markdown, that environment should also be implementable within Docker, but this wiki does not cover how to set that up (though it should be conceptually similar). A template Dockerfile is provided at `src/docker/dockerfile_template/Dockerfile` with example code for creating a Dockerfile that includes JupyterLab. The template makes use of a [parent/base image](https://docs.docker.com/glossary/#parent-image) from [Docker Stacks minimal-notebook](https://jupyter-docker-stacks.readthedocs.io/en/latest/) that has JupyterLab and Python3 already configured in an Ubuntu environment. Full details on what else is installed on the parent image can be found [here](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). The recommended operating system for repo Docker images is Ubuntu since it is a well-supported and popular Linux distribution, and this simplifies the installation of Docker, and R if desired. As a general recommendation, the same version of Ubuntu should be used across all the images in your repository. This helps to ensure that the same software and packages are available across images, reducing a potential source of errors.

Jupyter Notebooks within Jupyter Lab have default settings that you may wish to permanently change. This can be done by modifying the `src/docker/jupyter_settings/overrides.json` JSON file with specifications for the desired parameters. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` uses a `COPY` command to store this file within the Docker image environment so that those settings load each time a container is created. Descriptions of parameter options for various extensions enabled in Jupyter Lab can be found at `https://github.com/jupyterlab/jupyterlab/blob/4.0.x/packages/<EXTENSION NAME>/schema/tracker.json` where `<EXTENSION NAME>` is the name of the Jupyter Lab extension of interest. In the `overrides.json` file the extension names are after `@jupyterlab/` but before the `:`.


### Integrating R with JupyterLab

Although JupyterLab by default includes a [kernel](https://docs.jupyter.org/en/latest/projects/kernels.html) for making Python notebooks, installing a kernel for R requires additional steps. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes a section for installing R, along with several R packages that are included in the [Docker Stacks r-notebook](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html). One of these packages is [IRkernel](https://github.com/IRkernel/IRkernel) which is needed to link R with Jupyter. The code to configure IRkernel is also included in the Dockerfile template. The installation of R uses the [mamba package manager](https://mamba.readthedocs.io/en/latest/), and the R packages are installed using [devtools](https://devtools.r-lib.org/). This approach simplifies the process of specifying and installing specific versions of R and R packages. Mamba installs R using the [r-base](https://anaconda.org/conda-forge/r-base) conda-forge package, so any version of R supported by that package can be specified and installed.

### Installing specific version of R and Python packages

For reproducible research purposes, it is recommended to always specify the version of the packages you are installing. **_Otherwise, the same Dockerfile built at different timepoints may produce Docker images with unkowingly differing versions of software._** Because R and Python are two of the more commonly used languages for bioinformatics and data science work, the template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes sections for specifying package versions for these two languages. As mentioned above, the approach for doing this for R packages is to take advantage of `devtools`:

```bash
Rscript -e 'devtools::install_version( \
  package = "<INSERT PACKAGE NAME HERE>", \
  version = "<INSERT PACKAGE VERSION HERE>", \
  repos = "<INSERT PACKAGE REPOSITORY URL HERE>" \
)'

# Example:
# Rscript -e 'devtools::install_version( \
#   package = "tidymodels", \
#   version = "1.1.1", \
#   repos = "https://mirrors.nics.utk.edu/cran/" \
# )'

```

The above code snippet is the backbone of this approach. As long as you know the package name (lettercase matters!), version, and source code repository (`https://mirrors.nics.utk.edu/cran/` for CRAN packages), it behaves similarly to `install.packages()` from the end-user perspective. Sometimes it can be unclear up front what version of R you need to specify in the Dockerfile. This can be resolved by pulling the [Docker Stacks minimal-notebook image](https://hub.docker.com/r/jupyter/minimal-notebook/tags?page=1&name=ubuntu) for the version of Ubuntu you want, starting a container from it, then using mamba to check compatible R versions:

```bash
### Example of identifying R version for Ubuntu 22.04 ###

# Get Docker image for Ubuntu 22.04
docker pull jupyter/minimal-notebook:x86_64-ubuntu-22.04

# Start bash session as sudo user on interactive Docker container from pulled Docker image
docker run --platform linux/amd64 -u root --rm -it jupyter/minimal-notebook:x86_64-ubuntu-22.04 /bin/bash

# List compatible R versions in conda-forge channel from within Docker container bash session
mamba search conda-forge::r-base

```

You may run into a simlar problem with knowing what R package version you can specify, or whether you need to install dependencies as well. The best way to figure this out is to do an interactive, exploratory installation session within Docker. You have two options for how to do this:

1. **Use the Docker Stacks minimal-notebook image pulled from DockerHub for identifying the R version to install.** For this option, start an interactive bash session as the sudo/root user using the pulled Docker image. Interactively run all the commands inside the bash session (i.e., copy and paste without Dockerfile prefixes like `RUN`) from the "Including R" section of the Dockerfile template at `src/docker/dockerfile_template/Dockerfile`. This installs R pre-requisites, R, and a core set of R packages. At this point you can start R and use `install.packages` or similar to test install the package you want. The R function `utils::packageVersion` will give you the version of an installed package. This should give you the information you need to modify the "Adding R packages" section of the template Dockerfile.

1. **Use a [Docker Stacks r-notebook](https://hub.docker.com/r/jupyter/r-notebook/tags) from DockerHub for the R version you plan to install.** This is similar to the previous option except after you start a bash session in the Docker container, you can immediately start an R session to install packages and check versions. The caveat is that the Docker Stack r-notebook differs slightly from the template Dockerfile in the R pre-requisites and core R packages installed. This may increase the chances that you miss a needed dependency that causes your Dockerfile to fail to build. If this happens you can simply switch to the first option for identifying package versions and dependencies.

For Python packages, the code snippet below specifies how to install specific versions of packages using mamba:

```bash
RUN mamba install --quiet --yes '<INSERT PACKAGE NAME HERE>=<INSERT PACKAGE VERSION HERE>'

# Example:
# RUN mamba install --quiet --yes 'scikit-learn=1.4.0'

```

By default the [conda-forge](https://anaconda.org/conda-forge) package channel (i.e., package database) is the only one mamba will search. If your package is only available through another channel, the channel can be added using the following command:

```bash
RUN conda config --append channels <CHANNEL NAME> --file /opt/conda/.condarc

# Example:
# RUN conda config --append channels bioconda --file /opt/conda/.condarc
```

### Including the AWS CLI

The AWS command line interface (CLI) enables users to programmatically access AWS resources. Incorporating this into a Dockerfile is fairly straightforward assuming Python and the necessary Linux packages are already installed. The template Dockerfile at `src/docker/dockerfile_template/Dockerfile` includes a section for installing the CLI.

</details>

---
## Building an image

<details>

<summary>Expand for section details</summary><br />

The general workflow for building a Docker image is as follows:
1. Run `git pull` from the main develop branch of your repository to make sure the codebase is updated.
1. Create and switch to a new git branch `docker_<IMAGE NAME>` where `<IMAGE NAME>` is the Docker image name. Remeber to use only lowercase alphanumeric and underscore characters.
1. Create directory `src/docker/<IMAGE NAME>/`.
1. Construct the initial Dockerfile. Commit changes to the repo branch.
1. Use `docker build` or `docker buildx build` to build a Docker image.
1. Check the build logs for any build errors. More complex issues can be debugged by running an interactive Docker session from Docker Stacks minimal-notebook or r-notebook as described in the previous section. Retry the image build and repeat as needed.
1. Start an interactive session from the built image. Verify that all explicitly installed packages will load.
1. Update `src/docker/README.md`.
1. Push image to DockerHub. Commit changes to the repo branch.
1. Submit pull request to merge the Docker development branch back into the main develop branch.

To build an x86-64/amd64 architecture compatible Docker image, use the following build command _from a machine using the x86-64 architecture_:

```sh
# Working dir must be src/docker
image_name=<IMAGE NAME>
docker build \
  --rm \
  --file ${image_name}/Dockerfile \
  --tag <DOCKERHUB USERNAME>/${image_name}:<TAG> \
  . \
    > ${image_name}/build_stdout.log \
    2> ${image_name}/build_stderr.log
```

The format for `<TAG>` should be `yyyymmddhhmm_x86_64` where the prefix is the timestamp, and the suffix is the computer architecture on which Docker will be run. For example, the tag `202302241705_x86_64` signifies an image built on February 24, 2023 at 17:05 that is compatible with the x86-64 architecture. Note that some computers use the ARM64 architecture, such as some newer models of Apple computers, but these are able to run Docker containers from x86-64 images by using the `docker run --platform linux/amd64` option. On Macs this runs an emulator, Rosetta, to solve the architecture conflict issue. Check the [Docker Desktop installation instructions for Macs with Apple silicon chips](https://docs.docker.com/desktop/install/mac-install/) to ensure that your Docker environment is configured appropriately, mainly that Rosetta is installed. The `<DOCKERHUB USERNAME>` is the DockerHub account that holds/that you want to hold the repository for your image. **_Naming conventions should be only lowercase alphanumeric and underscore characters._** The `build_*.log` files keep a log of your build progress and should be checked after building for any errors. A built image should also be tested by starting a container from it with an interactive bash session, then starting R and/or Python3 and checking that all the packages you specified to install will load.

You can also explicitly specify x86-64 architecture Docker image building using `buildx` as follows:

```sh
# Working dir must be src/docker
image_name=<IMAGE NAME>
docker buildx build \
  --rm \
  --file ${image_name}/Dockerfile \
  --tag <DOCKERHUB USERNAME>/${image_name}:<TAG> \
  --load \
  --platform linux/amd64 \
  . \
    > ${image_name}/build_stdout.log \
    2> ${image_name}/build_stderr.log
```

This can be helpful if you are not using an x86-64 machine. More info about `buildx` can be found [here](https://docs.docker.com/engine/reference/commandline/buildx_build/). Depending on your compute environment, you may need to create a new [builder](https://docs.docker.com/build/builders/). You will know because `docker buildx build` will raise an error telling you that you need to [select a builder](https://docs.docker.com/build/builders/#selected-builder). If needed, you can create a builder using [`docker buildx create`](https://docs.docker.com/engine/reference/commandline/buildx_create/).

</details>

---
## Starting a container

<details>

<summary>Expand for section details</summary><br />

The process to start a Docker container varies depending

# Bash session only

For Docker containers with Jupyter Lab included, starting a Jupyter Lab session can be accomplished by calling:

```sh
docker run -p <host_port_number>:8888 -v <host_absolute_path_to_repo_root>:/<repo_name> --rm -t <image_tag> jupyter lab /<repo_name>
```

Assuming `<host_port_number>` is `8889`, the Jupyter session can be accessed via your web browser using the URL `http://127.0.0.1:8889/lab?token=<token_value>` where `<token_value>` is provided as command line output after calling `docker run`.

### Including AWS credentials

TODO

### Including host network configuration

TODO

---

## Accessing Jupyter on AWS

TODO


</details>

---
## Code linting for Python and R

<details>

<summary>Expand for section details</summary><br />

To promote consistent code styling for R and python scripts. The `code_linter` Docker image is provided to check code style and syntax errors for Python and R code in `src/{python,r}/`.

An example template of how to run R code linting:

```
docker run \
  --rm \
  -v /shared/bquach/<repository name>:/<repository name> \
  -t <docker image name>:<docker image tag> \
  lint.R \
    --config /<repository name>/src/r/.lintr \
    /<repository name>/<path to .R file>
```

An example of how to run python code linting:

```
docker run \
  --rm \
  -v /shared/bquach/<repository name>:/<repository name> \
  -t <docker image name>:<docker image tag> \
  pylint <repository name>/<path to .py file>
```

</details>