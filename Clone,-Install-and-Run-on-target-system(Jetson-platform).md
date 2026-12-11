This document contains software installation instructions for most FRAMOS Sensor Module Ecosystem devices on Nvidia Jetson platforms (AGX Orin, Orin Nano, Orin NX and Thor).
Furthermore, customer will be able to modify and rebuilt example applications, and use additional software in order to stream from an image sensor.

The FRAMOS Sensor Module Ecosystem Software Package includes LibSV - library for developing V4L2 applications, as well as sample applications demonstrating the usage of this library. In addition, the Software Package provides other tools and instructions on how to use them for streaming from an image sensor, such as LibArgus (developed by Nvidia) or GStreamer.

## Prerequisites

- Target System with installed FRAMOS Sensor Driver

- Target System with Internet access, required for automatic installation of the dependencies


## Clone, Install and Run
An automated installation script covers the installation of OpenCV, LibSV and other required libraries. To install these libraries, execute the following commands

1. Clone the Framos git repository to the Home directory on the Jetson platform:
  ```
  cd ~
  
  git clone https://github.com/framosimaging/framos-jetson-libsv.git
  ```
2. Checkout to the "Framos branch" depending on which version of the Nvidia JetPack(L4T) you flashed the platform with
    - **Example:** For Jetpack/L4T version 7.2.1/39.2.1 checkout to Framos branch l4t-r39.2.1

       ```
       cd ~/framos-jetson-libsv

       git checkout l4t-r39.2.1
       ```

     - "Framos branch" for desired Jetpack/L4T version can be found in [Short procedure table](https://github.com/framosimaging/framos-jetson-libsv?tab=readme-ov-file#short-procedure)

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