<font size = "6"> **FRAMOS Sensor Module Ecosystem - Software User Guide** </font>

<font size = "5"> Version Info </font> <br>
Version: 3.4.0 <br>
Date: 2024-05-29

# Table of Contents
- [Table of Contents](#table-of-contents)
- [1. Basic Installation](#1-basic-installation)
  - [1.1 Prerequisites](#11-prerequisites)
  - [1.2 Automatic installation of required libraries](#12-automatic-installation-of-required-libraries)
  - [1.3 Manual installation](#13-manual-installation)
    - [1.3.1 Installation of the OpenCV library](#131-installation-of-the-opencv-library)
    - [1.3.2 Installation of the LibSV library](#132-installation-of-the-libsv-library)
    - [1.3.3 Installation of the additional required libraries](#133-installation-of-the-additional-required-libraries)
- [2. Software usage](#2-software-usage)
  - [2.1 Building and using LibSV examples](#21-building-and-using-libsv-examples)
    - [2.1.1 Using the generic prebuilt examples](#211-using-the-generic-prebuilt-examples)
    - [2.1.2 Building examples](#213-building-examples)
  - [2.2 LibArgus example](#22-libargus-example)
    - [2.2.1 Using the prebuilt example](#221-using-the-prebuilt-example)
    - [2.2.2 Building argus\_camera example](#222-building-argus_camera-example)
  - [2.3 Other V4L2 Software](#23-other-v4l2-software)
    - [2.3.1 V4L2 debug applications](#231-v4l2-debug-applications)
    - [2.3.2 V4L2 NV Extensions API](#232-v4l2-nv-extensions-api)
    - [2.3.3 GStreamer](#233-gstreamer)
- [3. Appendix](#3-appendix)
  - [3.1 V4L2 API - Supported Features](#31-v4l2-api---supported-features)
    - [3.1.1 Timestamps in LibSV](#311-timestamps-in-libsv)
  - [3.2 Known issues](#32-known-issues)
    - [3.2.1 Known issues on Nvidia Jetson platforms](#321-known-issues-on-nvidia-jetson-platforms)
- [4. Revision History](#4-revision-history)




# 1. Basic Installation

Getting started with [FRAMOS Sensor Module Ecosystem](https://www.framos.com/en/fsm-startup) and FSM_Jetson-*_UserGuide.

This document contains software installation instructions for most FRAMOS Sensor Module Ecosystem devices on Nvidia Jetson platforms (AGX Orin, Orin Nano, and Orin NX).
Furthermore, customer will be able to modify and rebuilt example applications, and use additional software in order to stream from an image sensor.

The FRAMOS Sensor Module Ecosystem Software Package includes LibSV - library for developing V4L2 applications, as well as sample applications demonstrating the usage of this library. In addition, the Software Package provides other tools and instructions on how to use them for streaming from an image sensor, such as LibArgus (developed by Nvidia) or GStreamer.

## 1.1 Prerequisites

- Target System with installed FRAMOS Sensor Driver (see `FSM_Jetson_UserGuide`)

- Target System with Internet access, required for automatic installation of the dependencies

- `framos-libsv*.tar.gz` package copied to the Target System
  - The `framos-libsv*.tar.gz` package can be copied to the home directory on the Target System using the SSH as shown below:

    ```
    scp ~/Downloads/framos-libsv*.tar.gz <Target System user name>@<Target System IP address>:.
    ```   
  - On the Target System, extract the archive to `home` directory:
    
    ```
    cd
    tar xvzfp framos-libsv_*_arm64.tar.gz
    ```

Next steps describe installation procedures of required software libraries. These libraries can be installed using an automated script as described in the [following chapter](#12-automatic-installation-of-required-libraries) or manually, following the instructions in chapter [1.3 Manual installation](#13-manual-installation).

## 1.2 Automatic installation of required libraries
An automated installation script covers the installation of OpenCV, LibSV and other required libraries. To install these libraries, execute the following commands

```
cd ~/framos-libsv/bin/
sudo ./install.sh
```

## 1.3 Manual installation 
Each  library can be also installed individually as described in the following subchapters.

### 1.3.1 Installation of the OpenCV library

1. Copy the content of extracted `opencv/lib` directory to `/usr/lib/`:
    ```
    sudo cp -R ~/framos-libsv/opencv/lib/* /usr/lib/.
    ```
2. Copy the content of the extracted `opencv/include` directory to `/usr/local/include/`:
    ```
    sudo cp -R ~/framos-libsv/opencv/include/* /usr/local/include/.
    ```
3. Copy the content of the extracted `opencv/share` directory to `/usr/local/share/`:
    ```
    sudo cp -R ~/framos-libsv/opencv/share/* /usr/local/share/.
    ```
4. Rebuild library cache
    ```
    sudo ldconfig
    ```

### 1.3.2 Installation of the LibSV library

1. Copy the content of the extracted `libsv/lib` directory to `/usr/lib/`:
    ```
    sudo cp -R ~/framos-libsv/libsv/lib/* /usr/lib/.
    ```
2. Copy the content of the `include` directory to `/usr/local/include/`:
    ```
    sudo cp -R ~/framos-libsv/libsv/include/* /usr/local/include/.
    ```
3. Rebuild library cache
    ```
    sudo ldconfig
    ```
    

### 1.3.3 Installation of the additional required libraries

1. add `universe` repository:
    ```
    sudo add-apt-repository universe
    sudo apt-get update
    ```
2. install `libgtkglext1` and `libcanberra-gtk0` libraries:
    ```
    sudo apt-get install libgtkglext1 libcanberra-gtk0
    ```



&nbsp;
# 2. Software usage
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

## 2.1 Building and using LibSV examples
The Software Package provides a prebuilt version of examples, as well as the source version, which can be modified and rebuilt.

Prerequisites for running and building example applications:
- Installed OpenCV, LibSV, Jetson Multimedia API, libgtkglext1 and libcanberra-gtk0 libraries
- The gcc and g++ compilers are required for building examples from source

The gcc and g++ compilers can be installed with the following command:

```
sudo apt install build-essential
```

### 2.1.1 Using the generic prebuilt examples
The prebuilt examples are available in `~/framos-libsv/libsv/bin/`, while the argus_camera example is installed to `~/framos-libsv/libargus`

The command below demonstrates how to launch the `display_image` example, but is also applicable to the other examples.

```
~/framos-libsv/libsv/bin/display_image
```



### 2.1.2 Building examples

LibSV examples can be modified and rebuilt from source.
1. The Jetson Multimeda API package must be installed. To install this package, connect the Target System to the Internet and execute the following command:

   ```
   sudo apt update && sudo apt install nvidia-l4t-jetson-multimedia-api
   ```


2. Modify the source code in `~/framos-libsv/libsv/examples` as needed using your preferred text editor, and launch the build script:

   ```
   ~/framos-libsv/libsv/examples/bin/build.sh
   ```

   This script will build all examples and place the resulting binaries in the `~/framos-libsv/libsv/examples/build` directory. To launch the built `display_image` example, execute the following command:

    ```
    ~/framos-libsv/libsv/examples/build/display_image
    ```

## 2.2 LibArgus example

- **Note**: LibArgus is supported on the Nvidia Jetson platforms only
- The LibArgus library is automatically installed with L4T OS, and is using the hardware Image Signal Processing available on Nvidia Jetson platforms.
- The sources of LibArgus examples are provided by Nvidia as part of the Jetson Multimedia API.

### 2.2.1 Using the prebuilt example
The `argus_camera` can be launched by the following command:

   ```
   ~/framos-libsv/libargus/argus_camera
   ```

The `argus_camera` accepts also command line arguments. A list of all available arguments can be obtained by executing the following command:

   ```
   ~/framos-libsv/libargus/argus_camera -h
   ```

To select the resolution in `argus_camera` application, launch it with `-h` argument and look under `--sensormode` property, where all supported resolutions are listed. An example command for selecting the first supported resolution is shown below:

   ```
   ~/framos-libsv/libargus/argus_camera --sensormode=0
   ```

### 2.2.2 Building argus_camera example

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

## 2.3 Other V4L2 Software
### 2.3.1 V4L2 debug applications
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

### 2.3.2 V4L2 NV Extensions API
The Software Package also provides examples of using the libv4l2_nvargus interface for streaming. More information about this interface can be found on https://docs.nvidia.com/jetson/l4t-multimedia/group__V4L2Argus.html. There are three examples equivalent to the examples described in [2. Software usage](#2-software-usage):

- acquire_image_isp
- display_image_isp
- save_image_isp

Furthermore, these examples are provided as prebuilt binaries and as source files. The prebuilt binaries are available in `~/framos-libsv/libsv/bin` directory.
To launch the `display_image_isp` , execute the following command:

```
~/framos-libsv/libsv/bin/display_image_isp
```

These examples can also be modified and rebuilt, using the same procedure as described in [2.1.3 Building examples](#213-building-examples).
More information can be found inside Readme file in `~/framos-libsv`.

### 2.3.3 GStreamer
GStreamer is a framework for creating streaming media applications. Its features can be used  within C++ or Python applications, as well as directly through the Linux command line using the `gst-launch` tool. The `nvarguscamerasrc` GStreamer plugin required for streaming can be installed with the following command:

```
sudo apt install nvidia-l4t-gstreamer
```

A basic example of gst-launch tool pipeline for the Linux command line is shown below, where the first detected sensor is used for streaming in its first mode.
```
gst-launch-1.0 -v nvarguscamerasrc sensor-id=0 sensor-mode=0 ! nv3dsink
```

Use the `CTRL+C` to stop GStreamer application.

&nbsp;
# 3. Appendix

## 3.1 V4L2 API - Supported Features

### 3.1.1 Timestamps in LibSV
Each acquired frame in LibSV has a timestamp provided by the V4L2 driver on the specific platform. The examples below show how to acquire time stamps in `acquire_image` and `acquire_image_c` application.

The `acquire_image` source code must be modified in order to acquire time stamps. One of the possible ways to achieve this is shown in the snippet below, where the `CaptureImage()` function in `acquire_image.cpp` file was modified.

![time stamps](./docs/images/acquire_image_timestamps.png)

The output on modified `acquire_image` is shown below, where an image sensor was started streaming with 10 fps.

![time stamps output](./docs/images/acquire_image_timestamps_output.png)

The values in the fourth column in the output represent the time in seconds since the Target System is up and running. The values in the last column represent the time in microseconds passed since last second. To put in another way, the difference between any two consecutive values from the last column represents the duration of a frame, which when inverted, shows an actual number of frames per second. For example:

1/((716135 - 616141)*10^-6) = 10.000 fps

&nbsp;

Equivalent modifications for the `acquire_image_c` application are shown in the snippet below.

![time stamps C](./docs/images/acquire_image_c_timestamps.png)

## 3.2 Known issues
Issues that are known are listed in this chapter. If the specific issue has a workaround, this is also described.

### 3.2.1 Known issues on Nvidia Jetson platforms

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

&nbsp;
# 4. Revision History

| Version | Date       | Description                                                  |
| ------- | ---------- | ------------------------------------------------------------ |
| 3.4.0   | 2024-05-29 | Updated chapters "1.2 Automatic installation of required libraries", "2. Software Usage", "2.3.3 GStreamer". |
| 3.3.0   | 2024-04-15 | Updated chapter "1. Basic Installation". Removed chapter "2.1.2 Using the prebuilt ToF example". |
| 3.2.0   | 2023-09-15 | Updated chapter "1. Basic Installation".                      |
| 3.1.0   | 2023-03-15 | Added chapter "2.1.2 Using the prebuilt ToF example". Updated chapters "2.2 LibArgus example", "2.3.1 V4L2 debug applications", "3.1.1 Timestamps in LibSV".                        |
| 2.3.0   | 2022-08-03 | Added chapter "Install the VTK library". Updated chapters "Using and building LibSV examples". |
| 2.1.0   | 2021-11-05 | Added chapter "V4L2 NV Extensions API". Supported platform TX2 NX. Updated chapters "Using and building LibSV examples", "Using and building LibArgus examples" and "Known issues". |
| 2.0.0   | 2021-04-16 | Added instructions for .deb package.                          |
| 1.0.2   | 2020-12-01 | Minor bug fixes and improvements.                             |
| 1.0.1   | 2020-03-19 | Updated chapter: "Using LibArgus examples".                   |
| 1.0.0   | 2020-03-05 | Initial release.                                              |