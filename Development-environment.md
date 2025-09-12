Here are some instructions for setting up a development environment for HALFpipe for different use cases. In most situations, we recommend using VS Code for development within a container, see the introduction [here](https://code.visualstudio.com/docs/devcontainers/containers).

# 1. Light Installation
This installation does not include all the dependencies necessary for `halfpipe` e.g. FSL. It is intended to be used for light development that does not require fully running the pipeline. As a result, not all features and tests will be supported. To access the full capabilities use the distributed container.

## On amd64 architecture (no container)
### 1. Create the environment
> NOTE: [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html) is recommended as an alternative to `conda`. With `micromamba` installed, simply replace the `conda` commands below with `micromamba`.

We create a `micromamba`/`conda` environment that installs HALFpipe to manage the complex dependencies.
```bash
conda create --yes \
    --name "halfpipe" \
    --channel "conda-forge" \
    --channel "https://conda.fmri.science" \
    --channel "https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/public" \
    halfpipe
```

### 2. Activate the environment
```bash
conda activate halfpipe
```

### 3. Install editable HALFpipe
Now within the environment we download the HALFpipe code from github and use `pip` to install it as editable. This overwrites the previously installed version, and we specify installation without dependencies since we already have them from step 1.
```bash
git clone https://github.com/HALFpipe/HALFpipe.git
cd HALFpipe
pip install --no-deps --editable .
```
## On arm64/other architecture (minimal container)
> NOTE: This has only been tested on apple silicon.  

Since HALFpipe only supports amd64, we have to use a container to provide the platform translation. 

### 1. Pull a docker image with micromamba installed
```bash
docker pull mambaorg/micromamba:latest
```

### 2. Run the docker image
```bash
docker run --rm -it --platform linux/amd64 mambaorg/micromamba
```

### 3. Follow the steps above for 'On amd64 architecture'
Use `micromamba` as the command.

# 2. Full Installation (HALFpipe container)

### 1. Download the HALFpipe container
> NOTE: This is requires ~24 GB of space.

We download the latest version of the container for development, this will always be named `latest` in dockerhub and is not necessarily equivalent to the current stable release.

```bash
docker pull --platform linux/amd64 halfpipe/halfpipe:latest
```

### 2. Run the container
We pass the `--entrypoint bash` flag to open a terminal in the container rather than accessing the UI.
```bash
docker run --rm -it --entrypoint bash --platform linux/amd64 halfpipe/halfpipe
```

### 3. Install the FreeSurfer license 
```bash
echo "bGVhLndhbGxlckBjaGFyaXRlLmRlCjI3OTk5CiAqQ2R5NnNBR1BoQWlrCiBGU2t2cmduNFc0UXhRCg==" | base64 --decode > $FREESURFER_HOME/license.txt
```

### 4. Install editable HALFpipe
Now within the container we download the HALFpipe code from github and use `pip` to install it as editable. This overwrites the previously installed version, and we specify installation without dependencies since we already have them from the container.
```bash
git clone https://github.com/HALFpipe/HALFpipe.git
cd HALFpipe
pip install --no-deps --editable .
```

### 5. Run unit tests
```bash
py.test tests/workflows/
```

# 3. Build custom Docker container
1. `docker buildx build --platform="linux/amd64" --tag="halfpipe/halfpipe" --progress="plain" --load .`