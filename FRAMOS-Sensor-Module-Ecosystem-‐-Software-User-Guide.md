# Table of Contents
- [1. Getting Started](#1-getting-started)
- [2. Clone, Install and Run on target system(Jetson platform)](#2-clone-install-and-run-on-target-systemjetson-platform)
  - [2.1 Prerequisites](#21-prerequisites)
  - [2.2 Clone, Install and Run](#22-clone-install-and-run)
- [3. Software usage](#3-software-usage)
  - [3.1 Building and using LibSV examples](#31-building-and-using-libsv-examples)
    - [3.1.1 Using the generic prebuilt examples](#311-using-the-generic-prebuilt-examples)
    - [3.1.2 Building examples](#312-building-examples)
  - [3.2 LibArgus example](#32-libargus-example)
    - [3.2.1 Using the prebuilt example](#321-using-the-prebuilt-example)
    - [3.2.2 Building argus\_camera example](#322-building-argus_camera-example)
  - [3.3 Other V4L2 Software](#33-other-v4l2-software)
    - [3.3.1 V4L2 debug applications](#331-v4l2-debug-applications)
    - [3.3.2 V4L2 NV Extensions API](#332-v4l2-nv-extensions-api)
    - [3.3.3 GStreamer](#333-gstreamer)
  - [3.4 Building LibSV from source](#34-building-libsv-from-source)
- [4. Appendix](#4-appendix)
  - [4.1 V4L2 API - Supported Features](#41-v4l2-api---supported-features)
    - [4.1.1 Timestamps in LibSV](#411-timestamps-in-libsv)
  - [4.2 Known issues](#42-known-issues)
    - [4.2.1 Known issues on Nvidia Jetson platforms](#421-known-issues-on-nvidia-jetson-platforms)


# 1. Getting Started
## Disclaimer

Software provided in this package is in the prototype stage of development and is not intended for use in production.

## Supported platforms

- Jetson AGX Orin
- Jetson Orin Nano
- Jetson Orin NX
- Jetson Thor

## LibSV software library

### About 

LibSV (Streamlined V4L2 Library) is a software library that provides simplified and consistent control of sensors exposed using V4L2 API.

Main features of LibSV are:

- ease of use - simple interface that wraps the complex and low-level V4L2 API 
- consistency - consistent interface across all supported platforms

### Interface

Interfaces for following languages are provided:

- C++
- C

LibSV interface is documented in the file `/usr/include/sv/sv.h`.

### Examples

#### Available examples

- acquire_image   - basic C++ example that configures sensors and acquires images
- save_image      - C++ example that saves acquired images as raw files
- display_image   - C++ example that displays acquired images using OpenCV
- acquire_image_c - basic C example that configures sensor and acquires images
- save_image_c    - C example that saves acquired images as raw files

#### Executable examples

Executable examples are located in `libsv/bin` folder.

#### Example sources

Source code for examples is located in `libsv/examples` folder.

Examples can be built using the `libsv/examples/bin/build.sh` script.

Prerequisites for building:
- g++ compiler
- OpenCV 4.5.2
- libgtkglext1
- libcanberra-gtk0
- jetson_multimedia_api package
  - can be installed with `sudo apt install nvidia-l4t-jetson-multimedia-api`

### Platform-specific processing

Most user-space applications cannot handle raw data provided by image sensors. Moreover, different image pipelines on different platforms produce different raw outputs. Because of that, LibSV can reformat the raw data it acquires from image sensor into a raw format that most applications can handle and that is consistent across platforms. Note that using this feature may decrease performance. See examples for reference.

## Package contents

### `bin/`
- `install.sh` - script for installation of required libraries

### `Changelog.txt`
- Revision history for this package

### `docs/`

#### `docs/images/`
- Images required by FSM_Software_UserGuide.md

### `FSM_Software_UserGuide.md`
- User guide for this package

### `libargus/`

- `argus_camera` - example application that uses LibArgus software library to capture image from sensor, part of the Tegra Multimedia API
- `LICENSE.txt` - LibArgus license

### `libsv/`

#### `libsv/bin/`

- Executable LibSV examples

#### `libsv/examples/`

- Source code and build script for LibSV examples

#### `libsv/include/`

- LibSV library headers

#### `libsv/lib/`

- LibSV software library

### `opencv/`

- Headers, binaries, readme and license for OpenCV v4.5.2. It is used by LibSV examples to process and display image


## V4L2 NV Extensions API
This package also contains examples of using libv4l2_nvargus interface for streaming.

### Available examples
- acquire_image_isp - basic C++ example that configures sensors and acquires images
- save_image_isp    - C++ example that saves acquired images as raw files
- display_image_isp - C++ example that displays acquired images using OpenCV

### Executable examples

Executable examples are located in `libsv/bin` folder. For using the display_image_isp example, libgtkglext1 package is required.

### Examples source

Source code for examples is located in `libsv/examples` folder.

Examples can be built using the `libsv/examples/bin/build.sh` script.

Prerequisites for building:

- g++/gcc compiler
- OpenCV 4.5.2
- libgtkglext1
- libcanberra-gtk0
- jetson_multimedia_api package
  - can be installed with `sudo apt install nvidia-l4t-jetson-multimedia-api`

### Known issues - V4L2 NV Extensions API
- V4L2 NV Extensions API supports only one camera per process. Controlling two or more cameras from the same application is not possible. In case of multiple cameras, each camera can be controlled through its on instance of the application.
- Modes with 8bpp are not supported.
- On some sensors, the max frame rate for 12bpp modes is limited to the max frame rate of the same frame size in 10bpp mode.

# 2. Clone, Install and Run on target system(Jetson platform)

This document contains software installation instructions for most FRAMOS Sensor Module Ecosystem devices on Nvidia Jetson platforms (AGX Orin, Orin Nano, Orin NX and Thor).
Furthermore, customer will be able to modify and rebuilt example applications, and use additional software in order to stream from an image sensor.

The FRAMOS Sensor Module Ecosystem Software Package includes LibSV - library for developing V4L2 applications, as well as sample applications demonstrating the usage of this library. In addition, the Software Package provides other tools and instructions on how to use them for streaming from an image sensor, such as LibArgus (developed by Nvidia) or GStreamer.

## 2.1 Prerequisites

- Target System with installed FRAMOS Sensor Driver

- Target System with Internet access, required for automatic installation of the dependencies


## 2.2 Clone, Install and Run
An automated installation script covers the installation of OpenCV, LibSV and other required libraries. To install these libraries, execute the following commands

1. Clone the Framos git repository to the Home directory on the Jetson platform:
  ```
  cd ~
  
  git clone https://github.com/framosimaging/framos-jetson-libsv.git
  ```
2. Checkout to the branch depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
  ```
  cd ~/framos-jetson-libsv

  git checkout l4t-r39.2.1
  ```
  or
  ```
  cd ~/framos-jetson-libsv

  git checkout l4t-r39.2.1
  ```
3. An automated installation script covers the installation of OpenCV, LibSV and other required libraries. To install these libraries, execute the following commands:
  ```
  cd ~/framos-jetson-libsv/bin
  
  sudo ./install.sh
  ```
4. Run prebuilded apps, for example display_image:
  ```
  cd ~/framos-jetson-libsv/libsv/bin
  
  ./display_image
  ```

&nbsp;
# 3. Software usage
The Software Package provides the following examples for the LibSV:
 - acquire_image
   - basic sensor configuration - available controls: pixel format, frame size, gain, exposure, frame rate
   - displays the number of acquired images
   - available for C and C++
 - display_image
   - extended sensor configuration - available controls: basic + data rate, sensor mode, operation mode...
   - displays an actual image to the display monitor
   - available for C++
 - save_image
   - basic sensor configuration - available controls: pixel format, frame size, gain, exposure
   - saves specified number of frames as raw image to the separate files
   - available for C and C++

In addition, the Software Package provides one example for the LibArgus:
 - argus_camera 

- **Note**: This example is supported for all image sensors, except the IMX570 (ToF) sensor. Using the IMX570 with argus_camera will result in application crash, and the platform may need to be restarted.

## 3.1 Building and using LibSV examples
The Software Package provides a prebuilt version of examples, as well as the source version, which can be modified and rebuilt.

Prerequisites for running and building example applications:
- Installed OpenCV, LibSV, Jetson Multimedia API, libgtkglext1 and libcanberra-gtk0 libraries
- The gcc and g++ compilers and CMake are required for building examples from source

The gcc and g++ compilers can be installed with the following command:

```
sudo apt install build-essential
```

### 3.1.1 Using the generic prebuilt examples
The prebuilt examples are available in `~/framos-jetson-libsv/libsv/bin/`, while the argus_camera example is installed to `~/framos-jetson-libsv/libargus`

The command below demonstrates how to launch the `display_image` example, but is also applicable to the other examples.

```
~/framos-jetson-libsv/libsv/bin/display_image/display_image
```



### 3.1.2 Building examples

LibSV examples can be modified and rebuilt from source.
1. LibSV examples require OpenCV components for build. These components are installed with step 3. of the chapter [2.2 Clone, Install and Run](#22-clone-install-and-run). The Jetson Multimeda API and CMake packages must be installed. To install all required packages, connect the Target System to the Internet and execute the following command:

   ```
   sudo apt update && sudo apt install gcc g++ nvidia-l4t-jetson-multimedia-api cmake -y
   ```


2. Modify the source code in `~/framos-jetson-libsv/libsv/examples` as needed using your preferred text editor, and use the following commands to build the examples: 

   ```
    cd ~/framos-jetson-libsv/libsv/examples/
   ```

   ```
    mkdir build && cd build
   ```

   ```
    cmake .. && make
   ```

   The examples are built in `~/framos-jetson-libsv/libsv/examples/build` directory. To launch the `display_image` example, execute the following command:

    ```
    ~/framos-jetson-libsv/libsv/examples/build/display_image
    ```

## 3.2 LibArgus example

- **Note**: LibArgus is supported on the Nvidia Jetson platforms only
- The LibArgus library is automatically installed with L4T OS, and is using the hardware Image Signal Processing available on Nvidia Jetson platforms.
- The sources of LibArgus examples are provided by Nvidia as part of the Jetson Multimedia API.

### 3.2.1 Using the prebuilt example
The `argus_camera` can be launched by the following command:

   ```
   ~/framos-jetson-libsv/libargus/argus_camera
   ```

The `argus_camera` accepts also command line arguments. A list of all available arguments can be obtained by executing the following command:

   ```
   ~/framos-jetson-libsv/libargus/argus_camera -h
   ```

To select the resolution in `argus_camera` application, launch it with `-h` argument and look under `--sensormode` property, where all supported resolutions are listed. An example command for selecting the first supported resolution is shown below:

   ```
   ~/framos-jetson-libsv/libargus/argus_camera --sensormode=0
   ```

### 3.2.2 Building argus_camera example

1. Install Jetson Multimeda API as described in [2.1.2 Building examples](#213-building-examples).

2. Install required dependencies for argus_camera example:
   ```
   sudo apt install cmake build-essential pkg-config libx11-dev libgtk-3-dev libexpat1-dev libjpeg-dev libgstreamer1.0-dev    
   ```

3. Make a build directory in a location with writing permissions, for example in home directory:

   ```
   cd && mkdir argus_camera_build && cd argus_camera_build
   ```
4. Create makefiles:

   ```
   cmake /usr/src/jetson_multimedia_api/argus
   ```
5. Build argus_camera example:
   ```
   make argus_camera
   ```

   The executable file is located in `~/argus_camera_build/apps/camera/ui/camera`.
   These instructions were adapted from the `README.txt` provided by Nvidia in `/usr/src/jetson_multimedia_api/argus/`.

## 3.3 Other V4L2 Software
### 3.3.1 V4L2 debug applications
- This is an optional step as those packages are mostly for debug/validation usage when developing the drivers. 

1. Add `universe` repository:
    ```
    sudo add-apt-repository universe
    sudo apt update
    ```

2. Install the `qv4l2` application:
    ```
    sudo apt install qv4l2
    ```
    Launch the application with following command. Make sure an image sensor is connected to the Target System and driver is loaded:
    ```
    qv4l2 -R
    ``` 

3. Install the `v4l2` tool:
    ```
    sudo apt install v4l-utils
    ```

    To start the stream from the default device with 30 fps, execute the following command. Make sure an image sensor is connected to the Target System and driver is loaded:
    ```
    v4l2-ctl --stream-mmap --set-ctrl frame_rate=30000000
    ```

### 3.3.2 V4L2 NV Extensions API
The Software Package also provides examples of using the libv4l2_nvargus interface for streaming. More information about this interface can be found on https://docs.nvidia.com/jetson/l4t-multimedia/group__V4L2Argus.html. There are three examples equivalent to the examples described in [2. Software usage](#2-software-usage):

- acquire_image_isp
- display_image_isp
- save_image_isp

Furthermore, these examples are provided as prebuilt binaries and as source files. The prebuilt binaries are available in `~/framos-jetson-libsv/libsv/bin` directory.
To launch the `display_image_isp` , execute the following command:

```
~/framos-jetson-libsv/libsv/bin/display_image_isp
```

These examples can also be modified and rebuilt, using the same procedure as described in [2.1.3 Building examples](#213-building-examples).
More information can be found inside Readme file in `~/framos-jetson-libsv`.

### 3.3.3 GStreamer
GStreamer is a framework for creating streaming media applications. Its features can be used  within C++ or Python applications, as well as directly through the Linux command line using the `gst-launch` tool. The `nvarguscamerasrc` GStreamer plugin required for streaming can be installed with the following command:

```
sudo apt install nvidia-l4t-gstreamer
```

A basic example of gst-launch tool pipeline for the Linux command line is shown below, where the first detected sensor is used for streaming in its first mode.
```
gst-launch-1.0 -v nvarguscamerasrc sensor-id=0 sensor-mode=0 ! nv3dsink
```

Use the `CTRL+C` to stop GStreamer application.

## 3.4 Building LibSV from source
The LibSV can be build from source on any Nvidia Jetson platform. The packages required for build can be installed with the following command:
```
 sudo apt update && sudo apt install gcc g++ cmake -y
```

With the LibSV repository cloned to the ```home``` directory, the LibSV library can be build with the following commands:

```
 cd ~/framos-jetson-libsv/libsv/
```

```
 mkdir build && cd build
```

```
 cmake .. && make
```

The library will be built in ```~/framos-jetson-libsv/libsv/build``` directory.

&nbsp;
# 4. Appendix

## 4.1 V4L2 API - Supported Features

### 4.1.1 Timestamps in LibSV
Each acquired frame in LibSV has a timestamp provided by the V4L2 driver on the specific platform. The examples below show how to acquire time stamps in `acquire_image` and `acquire_image_c` application.

The `acquire_image` source code must be modified in order to acquire time stamps. One of the possible ways to achieve this is shown in the snippet below, where the `CaptureImage()` function in `acquire_image.cpp` file was modified.

![](https://github.com/framosimaging/framos-jetson-libsv/blob/l4t-r36.3/docs/images/acquire_image_timestamps.png)

The output on modified `acquire_image` is shown below, where an image sensor was started streaming with 10 fps.

![](https://github.com/framosimaging/framos-jetson-libsv/blob/l4t-r36.3/docs/images/acquire_image_timestamps_output.png)

The values in the fourth column in the output represent the time in seconds since the Target System is up and running. The values in the last column represent the time in microseconds passed since last second. To put in another way, the difference between any two consecutive values from the last column represents the duration of a frame, which when inverted, shows an actual number of frames per second. For example:

1/((716135 - 616141)*10^-6) = 10.000 fps

&nbsp;

Equivalent modifications for the `acquire_image_c` application are shown in the snippet below.

![](https://github.com/framosimaging/framos-jetson-libsv/blob/l4t-r36.3/docs/images/acquire_image_c_timestamps.png)

## 4.2 Known issues
Issues that are known are listed in this chapter. If the specific issue has a workaround, this is also described.

### 4.2.1 Known issues on Nvidia Jetson platforms

1. Error when launching `display_image` or `display_image_isp`: 

    ```
    error while loading shared libraries: libgtkglext-x11-1.0.so.0: cannot open shared object file: No such file or directory
    ```
    Make sure that the board is connected to the Internet and install the dependency manually:
    
    ````
    sudo apt update && sudo apt install libgtkglext1
    ````
    
2. Error when launching `display_image` or `display_image_isp`: 

    ```
    Failed to load module "canberra-gtk-module"
    ```

    Make sure that the board is connected to the Internet and install the dependency manually:

    ````
    sudo apt update && sudo apt install libcanberra-gtk0
    ````

3. Streaming with slave/master configuration, libArgus stops stream starting from sensor on connector J5 to J8. If the master is placed on the connector before the slave, it will be set to software standby and the slave sensor will lose trigger signals and won't output frames. That will cause argus to crash and reboot will be necessary.

    **Place slave sensors before master on FPA connectors.**

4. Frame rate and Exposure control ranges are updated after start stream. Driver is calculating one-line time reading current image sensor registers settings. Those registers are modified by driver depending on various image sensor configuration and set on start stream. After modifying those registers, one-line time is recalculated, and ranges of Frame rate and Exposure controls are updated.

5. If the driver is supporting different pixel formats on certain resolution, control ranges will be taken from the first mode (first supported pixel resolution) and it could be that before first stream those are not the maximum supported ranges by sensor for that resolution and pixel format. Control ranges will be correctly updated after the start stream.

6. V4L2 NV Extensions API supports only one camera per process. Controlling two or more cameras from the same application is not possible. In case of multiple cameras, each camera can be controlled through its own instance of the application.
