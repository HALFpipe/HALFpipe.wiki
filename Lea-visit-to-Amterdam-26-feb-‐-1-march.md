# Setting up the development environment

### Building conda packages
1. `docker buildx build --tag="builder" --target="builder" --platform="linux/amd64" --load .`
1. ``


Plan for consistency test
1. Create a test that downloads 3 participants from 3 datasets and processes them. 
2. Compare result with the reference results, which are manually preprocessed files with **HALFpipe 1.2.2**. Generate a consistency metric. 
3. Add a GitHub Actions workflow that runs this on every push to `main` with a criterion for success