## Using a conda environment

1. Configure `conda` to use `conda-forge` as the main channel by creating a `.condarc` file in your home directory
```bash
cat <<EOF > ~/.condarc
channels:
  - conda-forge
EOF
```
2. Create the environment
```bash
mamba create --channel conda-forge --name halfpipe \
    "mamba" "python=3.11" "pip" "gdb" "nodejs" "gsl" "boa" "conda-verify"
```
3. Activate the environment
```bash
conda activate halfpipe
```
4. Download the HALFpipe code
```bash
git clone https://github.com/HALFpipe/HALFpipe.git halfpipe
cd halfpipe
```
5. Build the R math library
```bash
conda mambabuild --channel conda-forge recipes/rmath
mamba install rmath --use-local
```
6. Install dependencies
```bash
./install-requirements.sh --requirements-file requirements.txt
```
7. Install HALFpipe
```bash
pip install --no-deps --editable .
```

## Run unit tests using Docker

1. Open a shell in the container
`docker run --rm --interactive --tty --volume="/Users/vi/halfpipe:/halfpipe" --entrypoint="bash" --platform="linux/amd64" fmri.science/halfpipe`
1. Install FreeSurfer license 
`echo "bGVhLndhbGxlckBjaGFyaXRlLmRlCjI3OTk5CiAqQ2R5NnNBR1BoQWlrCiBGU2t2cmduNFc0UXhRCg==" | base64 --decode > $FREESURFER_HOME/license.txt`
1. Go to source code folder 
`cd /halfpipe`
1. Run tests
`py.test tests/workflow`

## Build custom conda packages using Docker
1. `docker buildx build --tag="builder" --target="builder" --platform="linux/amd64" --load .`