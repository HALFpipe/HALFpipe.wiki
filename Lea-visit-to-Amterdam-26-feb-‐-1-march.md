# Setting up the development environment

### Building conda packages
1. `docker buildx build --tag="builder" --target="builder" --platform="linux/amd64" --load .`
1. ``