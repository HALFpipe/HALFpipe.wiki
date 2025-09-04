## Using a conda environment

1. Create the environment
```bash
conda create --yes \
    --name "halfpipe" \
    --channel "conda-forge" \
    --channel "https://conda.fmri.science" \
    --channel "https://fsl.fmrib.ox.ac.uk/fsldownloads/fslconda/public" \
    halfpipe
```

2. Activate the environment
```bash
conda activate halfpipe
```

3. Download the HALFpipe code
```bash
git clone https://github.com/HALFpipe/HALFpipe.git halfpipe
cd halfpipe
```

4. Install HALFpipe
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