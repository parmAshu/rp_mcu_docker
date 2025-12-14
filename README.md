## How to generate the image?

`docker build -t <image-name> .`

## How to start the container?

`docker run -d -p 2222:22 -v <shared directory>:/home/shared:rw --name <container-name> <image-name>`