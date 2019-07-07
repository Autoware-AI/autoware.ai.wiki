To build or run Autoware, we strongly recommend using our Docker environments. Autoware newer than 1.6.0 is supported in Docker. In case you do not want to use Docker for installation, please follow the instruction provided by [Source Build](Source-Build).

## Generic `amd64` (64-bit x86) Docker

The preferred computing environment is listed below:

* Ubuntu 14.04 / 16.04 / 18.04
* Intel Core i7 (preferred), Intel Core i5, Intel Atom, AMD Ryzen 7 (preferred), AMD Ryzen 5
* 16GB to 32GB of RAM
* More than 30GB of Storage (SSD recommended)
* _Optional_: NVIDIA GTX GeForce GPU (980M or higher performance)

[>> Run in Generic x86 Docker](Generic-x86-Docker)
<!--
## `arm64`/`aarch64` (64-bit ARM) cross-build Docker

The preferred computing hardware is the same as above. The cross-build Docker images will allow you to build and run Autoware targeted for `arm64`-based hardware on an x86 machine.

[>> Run in Cross-build aarch64 Docker](aarch64-Cross-Build-Docker) -->

## NVIDIA DRIVE

We provide Docker environments for the NVIDIA DRIVE platform with support from NVIDIA Corporation. To access any of the following environments, you should have signed their NDA/SLA to access NVIDIA DevZone and, in some case, should have been authorized to access internal details of NVIDIA DriveWorks SDK.

#### DRIVE PX2

If you are using the DRIVE PX2 platform, you can choose Docker with or without NVIDIA DriveWorks. With NVIDIA DriveWorks, you may leverage NVIDIA self-driving capabilities, such as line detection and object detection using DriveNet. Without DriveWorks, on the other hand, all self-driving capabilities are covered by Autoware, thus for example object detection is based on SSD or YOLO2. For more details, try it our yourself.

Temporarily Unavailable

#### DRIVE Xavier

Coming soon.

## 96Boards

#### SynQuacer E

The preferred main memory size is 16GB to 32GB.

[>> Install to SynQuacer E](SynQuacer-E-Docker)
