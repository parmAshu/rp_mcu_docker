## How to generate the image?

`docker build -t <image-name> .`

## How to start the container?

`docker run -d -p 2222:22 -v <shared directory>:/home/shared:rw --name <container-name> <image-name>`

## How to create a pico-sdk project using this container?

1. **Connect to the running container** (password for `dev` is `dev123` as configured in the `Dockerfile`):

   ```bash
   ssh dev@<container ip address>
   ```

2. **Clone `pico-sdk` into `/home/shared`** so it persists on the host via the mounted `<shared directory>`:

   ```bash
   cd /home/shared
   git clone --recursive https://github.com/raspberrypi/pico-sdk.git
   ```

   *(If you already have `pico-sdk` cloned without submodules, run `git submodule update --init` inside it.)*

3. **Set `PICO_SDK_PATH`:**

   ```bash
   export PICO_SDK_PATH=/home/shared/pico-sdk
   echo 'export PICO_SDK_PATH=/home/shared/pico-sdk' >> ~/.profile
   ```

4. **Create a new project directory** inside `/home/shared` so the project and build outputs are accessible on the host:

   ```bash
   mkdir -p /home/shared/my_project
   cd /home/shared/my_project
   cp "$PICO_SDK_PATH/external/pico_sdk_import.cmake" .
   ```
