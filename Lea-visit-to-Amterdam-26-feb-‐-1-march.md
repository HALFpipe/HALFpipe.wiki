# Setting up the development environment

### Run unit tests in Docker
1. Open a shell in the container
`docker run --rm --interactive --tty --volume="/Users/vi/halfpipe:/halfpipe" --entrypoint="bash" --platform="linux/amd64" fmri.science/halfpipe`
1. Install FreeSurfer license 
`echo "bGVhLndhbGxlckBjaGFyaXRlLmRlCjI3OTk5CiAqQ2R5NnNBR1BoQWlrCiBGU2t2cmduNFc0UXhRCg==" | base64 --decode > $FREESURFER_HOME/license.txt`
1. Go to source code folder 
`cd /halfpipe`
1. Run tests
`py.test tests/workflow`

### Building conda packages
1. `docker buildx build --tag="builder" --target="builder" --platform="linux/amd64" --load .`
1. ``


Plan for consistency test
1. Create a test that downloads 3 participants from 3 datasets and processes them. 
1. Compare result with the reference results, which are manually preprocessed files with **HALFpipe 1.2.2**. Generate a consistency metric. 
1. Add a GitHub Actions workflow that runs this on every push to `main` with a criterion for success