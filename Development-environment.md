> NOTE: Halfpipe only support linux/amd64 architecture! Installation on arm64 (i.e. apple silicon) will fail with a message saying the halfpipe package can't be found.

This documentation is being updated, here are several different ways to set up a development environment for halfpipe:

# 1. Using a conda environment (without the container)
> NOTE: [micromamba](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html) is recommended as an alternative to `conda`. With `micromamba` installed, simply replace the `conda` commands below with `micromamba`.

> NOTE: This will ONLY work if you are using an amd64 architecture! If you are using another architecture (mac with apple silicon or windows) you MUST use a container.

### 1. Create the environment
We create a `micromamba`/`conda` environment that installs `halfpipe` to manage the complex dependencies.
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

### 3. Download the HALFpipe code
```bash
git clone https://github.com/HALFpipe/HALFpipe.git halfpipe
cd halfpipe
```

### 4. Install HALFpipe
Now within the environment we install an editable version of `halfpipe` for development without dependencies (we already have them). `pip` overwrites the previously installed version.
```bash
pip install --no-deps --editable .
```

# 2. Run unit tests using Docker

### 1. Open a shell in the container
`docker run --rm --interactive --tty --volume="/Users/vi/halfpipe:/halfpipe" --entrypoint="bash" --platform="linux/amd64" fmri.science/halfpipe`
### 1. Install FreeSurfer license 
`echo "bGVhLndhbGxlckBjaGFyaXRlLmRlCjI3OTk5CiAqQ2R5NnNBR1BoQWlrCiBGU2t2cmduNFc0UXhRCg==" | base64 --decode > $FREESURFER_HOME/license.txt`
### 1. Go to source code folder 
`cd /halfpipe`
### 1. Run tests
`py.test tests/workflow`

# 3. Build custom conda packages using Docker
1. `docker buildx build --tag="builder" --target="builder" --platform="linux/amd64" --load .`