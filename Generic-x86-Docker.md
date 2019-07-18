This page guides you on how to install and run Autoware on x86_64-based processors (Intel / AMD) using Docker. For other platforms, such as NVIDIA DRIVE, please check the [Docker page](Docker) to determine whether they are supported. To use the Autoware Docker images, you must complete 3 steps:

1. [Install Docker](#install-docker)
1. [_Optional_: Install the NVIDIA Docker Runtime](#optional-install-the-nvidia-docker-runtime)
1. [Run an Autoware Docker Image](#run-an-autoware-docker-image)

## Install Docker

For instructions on installing Docker for use with Autoware, see the [Docker Installation](docker-installation) page.

## _Optional_: Install the NVIDIA Docker Runtime

In order to support use of an NVIDIA GPU from a Docker container, you must install the NVIDIA Docker Runtime. To do this, see the [official installation instructions](https://github.com/NVIDIA/nvidia-docker/wiki/Installation-(version-2.0)).

**Note on supported versions**: Autoware supports NVIDIA Docker 2 with Ubuntu 18.04 or Ubuntu 16.04 on the host. However, users may run into trouble if they have the following configuration:

- Host uses Ubuntu 16.04
- Host uses NVIDIA Optimus graphics
- Docker uses Ubuntu 16.04 (ROS Kinetic)

In this configuration, users may receive the warning `Could not initialize OpenGL for RasterGLSurface, reverting to RasterSurface` when attempting to run a graphical application from within the container. All nodes which do not display graphics should run fine. To correct this, use the Ubuntu 18.04 Docker image or use different hardware. This is a known limitation of interactions between the NVIDIA Optimus graphics driver and NVIDIA Docker 2.

## Run an Autoware Docker Image

There are two ways to run Autoware in a docker image: You can run one of the pre-built docker images from Autoware or modify the Dockerfiles in the repository and build and run your own, custom image.

**Note on file locations**: Docker images older than version 1.12.0-beta.1 do not use the new installation method utilizing `autoware.ai.repos` so all source code and pre-built binaries can be found in the `/home/autoware/Autoware/ros` folder. Images for 1.12.0-beta.1 and newer will have their source code and pre-built binaries in `/home/autoware/Autoware`.

**Note on file permissions**: Previously, logging in to one of these docker containers using the `run.sh` script would attempt to set the permissions of all of the files in the Docker container to be the same as the user running the `run.sh` script so files could be easily copied back and forth between host and container. However, doing this correctly caused logging in to the containers to take an unacceptable amount of time (>5 minutes). To alleviate this, the containers no longer try to set the permissions and instead use the default `autoware` user in the containers. As a result, copying files from the container to the host or vice versa may create files with permission problems. To fix this, do the following:

1. Copy the files into the shared folder (`$HOME/shared_dir` on the host or `/home/autoware/shared_dir` in the container).
2. In the environment which is the target of the copy (host or container), `cd` to the shared directory and run `sudo chown -R $(id -u):$(id -g) *`. This will correctly set all of the files in the shared directory to be owned by the current user.
3. Copy the files out of the shared directory in the target environment (host or container).

### Case 1: Using Pre-built Autoware Docker Images
   The pre-built Autoware images include all of the necessary prerequisites for a given release of Autoware. By default, they also contain the Autoware source code for that release and pre-compiled binaries. To run one of these images:

1. Clone the `docker` repository and move into the `generic` docker folder.
   ``` bash
   $ git clone https://gitlab.com/autowarefoundation/autoware.ai/docker.git
   $ cd docker/generic
   ```

2. Use the `run.sh` script to start and enter the Docker container.
   ``` bash
   $ ./run.sh
   ``` 
   **Note 1**: By default, the above script will run a Docker image which is pre-compiled, based on Ubuntu 16.04 / ROS Kinetic, with CUDA / NVidia Docker support enabled, using the latest official release of Autoware. Several flags can be passed to the `./run.sh` script to change this behavior. Run `./run.sh -h` to see all available flags.
   
   **Note 2**: By default, the image will use the `latest-` Docker tag which will run the most recently-released version of Autoware. To change to an older version of Autoware, use the `-t` flag with the version (e.g. `./run.sh -t 1.10.0` for v1.10.0).

### Case 2: Creating a Custom Autoware Docker Image

1. Clone the `docker` repository and move into the `generic` docker folder.
   ``` bash
   $ git clone https://gitlab.com/autowarefoundation/autoware.ai/docker.git
   $ cd docker/generic
   ``` 

2. Before building the image, you can modify the Dockerfile files in the `generic` folder to change the generated image. Once you have modified them to your liking, build the docker image using the `build.sh` script: 
   ``` bash
   $ ./build.sh
   ```

  **Note**: Passing command-line flags to the `build.sh` script will change which Dockerfiles are used, what is included in the image, which version of ROS is used, and the name of the generated image. For more information, type: `./build.sh --help`.

3. By default, the `build.sh` script creates an image prefixed with `local-`. To run and enter the container that you just built using the default options, use the following command:
   ``` bash
   $ ./run.sh -t local
   ``` 

  **Note**: Several command-line options are available to change the default behavior of this script. To see them, type: `./run.sh --help`.