Here are some instructions for setting up a development environment for HALFpipe for different use cases. In most situations, we recommend using VS Code for development within a container, see the introduction [here](https://code.visualstudio.com/docs/devcontainers/containers).

# 1. Local Development

## A. Light Installation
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

## B. Full Installation (HALFpipe container)

### 1. Download the HALFpipe container
> NOTE: This is requires ~24 GB of space.

We download the latest version of the container for development, this will always be named `latest` in dockerhub and is not necessarily equivalent to the current stable release.

```bash
docker pull --platform linux/amd64 halfpipe/halfpipe:latest
```

### 2. Download the HALFpipe code
We recommend having the HALFpipe code on your local system and then mounting this file location to the container, in this set up if the container crashes during development the changes will be saved locally even if they have not yet been pushed to Github.
```bash
cd path/to/YOUR_WORKDIR
git clone https://github.com/HALFpipe/HALFpipe.git
```

### 3. Run the container
We pass the `--entrypoint bash` flag to open a terminal in the container rather than accessing the UI.
> NOTE: The argument following the `-v` flag mounts the folder at path before the `:` on your local machine to the path after the `:` in the container. You could name this whatever you want, here we assume you would want to name it the same thing.
```bash
docker run --rm -it --entrypoint bash --platform linux/amd64 -v path/to/YOUR_WORKDIR:/YOUR_WORKDIR halfpipe/halfpipe
```

### 4. Install the FreeSurfer license 
```bash
echo "bGVhLndhbGxlckBjaGFyaXRlLmRlCjI3OTk5CiAqQ2R5NnNBR1BoQWlrCiBGU2t2cmduNFc0UXhRCg==" | base64 --decode > $FREESURFER_HOME/license.txt
```

### 5. Install editable HALFpipe
Now within the container we download the HALFpipe code from github and use `pip` to install it as editable. This overwrites the previously installed version, and we specify installation without dependencies since we already have them from the container.
> NOTE: The path to the HALFpipe code `/YOUR_WORKDIR/HALFpipe` will depend on what you named `YOUR_WORKDIR` and where you put it in the container (see steps 2 & 3).
```bash
cd /YOUR_WORKDIR/HALFpipe
pip install --no-deps --editable .
```

### 6. Update git configuration
By default, the container will set the git credentials as HALFpipe which isn't useful for collaborative development - so it needs to be updated with your information.
```bash
git config --local user.email your@email.com
git config --local user.name "Your Name"
```

### 7. Run unit tests
```bash
py.test tests/workflows/
```

<!-- COMMENTED OUT BC NOT WORKING
 # 3. Extending the HALFpipe container
Say you want to add a feature that uses a package that is not installed in the `halfpipe/halfpipe:latest`. In order to work on that feature without having to install the package every time you run the container you will have to build a new docker image. Remember, docker images describe a particular environment that becomes interactive when we call `docker run [params] IMAGE` and generate the container. Whatever changes we make will vanish when that instance of the container exits (the original image is immutable).

### 1. Make a Dockerfile
First, make sure you are in the directory in which you want to create the file. A `Dockerfile` is a simple file (no extension) and docker expects it to be named `Dockerfile` - if you name it something else you will need to pass custom instructions when building the image later. You can create this file however you want, but follow along to do it directly from the terminal.

```bash
nano Dockerfile
```
This will open the `nano` text editor which you want to fill in as follows:
> NOTE: replace `command install YOUR_PACKAGE` with the appropriate installation commands! e.g. `pip install brainspace`
```
FROM halfpipe/halfpipe:latest

USER root

RUN command install YOUR_PACKAGE
```
Use `Ctrl+O` to save the file and `Ctrl+X` to exit `nano`.

### 2. Build the Docker image
Running this command will produce an image that will be stored by Docker where it keeps images locally (i.e. not in your current directory). We're not worried about sharing this image with collaborators and pushing to Dockerhub yet so simply name it how you want. The `.` at the end of the command says we want to use the `Dockerfile` at the current location to build the image.

> NOTE: Replace `YOUR_TAG` with something descriptive!

```bash
docker buildx build --platform linux/amd64 -t halfpipe/halfpipe:YOUR_TAG .
```

### 3. Run the new image
Check the image exists:
```bash
docker image ls
```
Then you can run your new image!
```bash
docker run --rm -it --entrypoint bash --platform linux/amd64 halfpipe/halfpipe:YOUR_TAG
```
-->

# 2. Compute Canada
> NOTE: Compute Canada interactive nodes do NOT have internet access, so some tests or other features that require downloading resources might fail. When developping using this method, be sure to include whatever test data or other files you need to access in `YOUR_WORKDIR`.

See [Compute Canada documentation](https://docs.alliancecan.ca/wiki/Visual_Studio_Code). We are using narval throughout this documentation.

### 1. Create a writable HALFpipe container using apptainer
On Compute Canada we use `apptainer` rather than docker for container management. Connect to narval and navigate to your working directory (referred to as `YOUR_WORKDIR` in these instructions) then load `apptainer`. We have to build a writable version of the container for development, this will create a sandbox directory (`halfpipe_latest_writable`) in the location you run it. Warning - this step can be slow.
```bash
module load apptainer
apptainer build --sandbox halfpipe_latest_writable docker://halfpipe/halfpipe:latest
```
We have to manually create the bind points:
```bash
mkdir halfpipe_latest_writable/project
mkdir halfpipe_latest_writable/scratch
mkdir halfpipe_latest_writable/YOUR_WORKDIR
mkdir -p halfpipe_latest_writable/lustre06/project
mkdir -p halfpipe_latest_writable/lustre07/scratch
```

### 2. Download HALFpipe code
Next download the HALFpipe code from github:
```bash
git clone https://github.com/HALFpipe/HALFpipe.git
```

<!--
### 2. Update your SSH config

Add the following lines to your ssh config file  ~/.ssh/config
> NOTE: This seems like its meant to manage the SSH jumping to the interactive node for you, it did not work for me but I will leave it here for the time being.
```
Host nc* ng* nl*
  ProxyJump narval
  User your_username
```
-->

### 3. Request an interactive node

> NOTE: Compute Canada has specific nodes set aside for interactive jobs that are 3 hours and less, requesting a job under that time means you will probably get a node close to right away. Requesting a longer interactive job might take hours/unknown amount of time.

In a seperate terminal on narval use [salloc](https://docs.alliancecan.ca/wiki/Visual_Studio_Code) and keep track of the `NODE_ID` of the interactive node when you are connected e.g:
```
$ salloc --time=3:0:0 --mem-per-cpu=200G --ntasks=1 --account=def-your_supervisor
salloc: Granted job allocation 1234567
salloc: Nodes NODE_ID are ready for job
```

### 4. Connect VS Code to the interactive node

In VSCode, start a new remote session and connect to narval:
- Press F1 or Ctrl+Shift+P to start the command prompt > in the Command Palette.
- Start typing Remote and select Remote-SSH: Connect to Host... > Remote-SSH: Connect to Host...
- Connect to narval.
> NOTE: You can interact w/ compute canada's two factor authentification through the same command palette box.
> TODO: I already had narval as a host for VS Code remote so am not totally sure how to set this up will update.

Next, connect to the interactive node
Open a terminal in VS Code (should be on narval):
```bash
ssh your_username@NODE_ID
```

### 5. Run the container
Navigate to your working directory, then open a terminal within the container (equivalent of using `docker run --entrypoint bash`).
```bash
module load apptainer
apptainer shell --writable --fakeroot --containall --bind ./:/halfpipe_dev halfpipe_latest_writable
```

### 6. Install editable version of HALFpipe
```bash
cd /YOUR_WORKDIR/HALFpipe
pip install --no-deps --no-index --no-build-isolation --editable .
```

### 7. Run tests
Before running tests, its worthwhile to create a custom directory for pytest outputs for easier debugging (leaving the default directory makes it hard to find where exactly the outputs are). HALFpipe logs information for each workflow and node.
```bash
cd /YOUR_WORKDIR
mkdir pytest_tmpdir
```

```bash
pytest --basetemp=/YOUR_WORKDIR/pytest_tmpdir tests/workflows/
```

### 7. Close your node
```
$ exit            # terminate the allocation
salloc: Relinquishing job allocation 1234567
```

> TODO: SSH Tunneling from interactive node to have internet & github access?
