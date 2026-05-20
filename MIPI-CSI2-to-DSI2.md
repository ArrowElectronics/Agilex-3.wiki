# Table of Contents
[Quick Start Guide](#quick-start-guide)\
[Build Instructions](#build-instructions)

## Quick Start Guide

This _Quick Start Guide_ describes the architecture of this reference design. It also describes the hardware and software setup needed to run it.

1. [Overview](#overview)
1. [Theory of Operation](#theory-of-operation)
1. Install the Quartus Prime Pro Programmer
1. [Configure the Board for the Demo](#configure-the-board-for-the-demo)
1. [Flash the FPGA configuration file](#flash-the-fpga-configuration-file). 
1. [Run the Demo](#run-the-demo)

## Overview

This reference design demonstrates the Agilex-3 MIPI capabilities. Video from the ams OSRAM Mira220 camera enters the Agilex-3 via the MIPI CSI-2 and goes though a few Video ISP modules and gets triple-buffered in a pseudoRAM. From there is is read, passes through more Video ISP and MIPI DSI-2, on its way to the DSI LCD panel.

In addition to live video, touching the screen displays a yellow frame at the finger position. As the user moves the finger on the screen, the yellow frame tracks it.

## Theory of Operation

The Mira220 is initialized to generate 1280x800 image at 30fps. MIPI camera data enters the Agilex-3 via the hard DPHY IP then enters the CSI-2 RX IP to be processed and sent out as an axi video streaming interface. It passes through White Balance and Demosaic IP to convert 12-bit Bayer to 24-bit RGB as 4 pixels in parallel. Since the pseudoRAM is 16MB and its controller is limited to 100MHz operation in evaluation mode, the video data needs to be scaled down. The scaling is done to 640x400 arbitrarily. From there the Video Frame Writer stores the frame in 3 rolling buffers (in the pseudoRAM).
<br>

On the output side, the Video Frame Reader IP reads image data from the pseudoRAM as 1 pixel in parallel, it goes through scaling up to regain the 1280x800 resolution. A mixer is used to allow the yellow frame overlay to occur, and a Test Pattern Generator for debug purposes, to be mixed in onto the displayed background image. The DSI-2 expects streaming data to be in "Full" variant, so a protocol converter IP is used to make that conversion. The DSI-2 takes the streaming video and applies user-programmed timing parameters to get a 1280x800 @60fps display on the DSI panel.

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/flow_diagram.png" width="800" hspace="20"/><br>

The Camera configuration file used by the Sensor Configuration Tool v1.4 is provided in the ***scripts*** subfolder. The user can modify it to obtain a different resolution. From that tool, a .csv file is exported and edited to look like the .txt file in the same folder. Initialization settings from the .txt file are used to populate the Mira220 .h file in the ***software/mipi_app*** subfolder.

In addition to setting up IP blocks in the Platform Designer tool, the user still does more initialization using a NIOS-V CPU. Selecting which video source drives the Mixer is done via user interaction by means of a terminal emulator running at 115200 baud.

<br>

The DSI timing is important and should match DSI LCD panel needs. The diagram below shows how parameter settings map into the video frame.

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/dsi_framing.png" width="500" hspace="20"/><br>

The timing diagrams below show how these parameters map into the video timing diagram.

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/dsi_timing.png" width="500" hspace="20"/><br>


<br>

### Block diagram.



The reference design includes

* Nios&reg; V/m Microcontroller
* Onchip RAM (64KB)
* DDR4 memory
* System ID peripheral
* Mailbox Client
* MIPI DPHY/CSI2
* Video & Vision Processing IP
* Push-Button
* 2x RGB LED
* Light Weight UART

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/csi2_dsi2_block_diagram.png" width="700" hspace="20"/><br>



## Configure the Board for the Demo

The following components are required for the demo:

* AXC3000 (TEI0131) development board,
* USB C Cable
* 2x jumper wires
* ams OSRAM Mira220 camera Kit "Mira220_RGB_mini_SB" (with lens) 
* Waveshare 8" 1280x800 DSI LCD display


### Assemble the Hardware

* Plug the USB Cable into the LCD display USB-C port
* Connect jumper wires to the LCD 5V/GND header pins
* Connect 15-pin FPC cable to the LCD panel with conductors facing up 

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/dsi_wires.png" width="500" hspace="20"/><br>

* Connect jumper wires to the AXC3000 5V/GND MKR header pins, which provides it with 5V from the LCD panel

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/axc3000_wires.png" width="300" hspace="20"/><br>

* Connect a 15-pin FPC to the Mira220 camera with the conductor side facing the camera PCB 

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/camera_cable.png" width="200" hspace="20"/><br>

* Connect the Mira220 camera to CRUVI adapter TEI0278 "Camera" connector via 15-pin FPC
* Connect the LCD Panel to the CRUVI adapter TEI0278 "Display" connector via 15-pin FPC

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/TEI-0278_connect.png" width="200" hspace="20"/><br><br>

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/csi2_dsi2.png" width="700" hspace="20"/><br>



<br>

## Flash the FPGA Configuration File

* Download the FPGA jic image [axe5000_top.jic](https://axe5000.s3.us-east-1.amazonaws.com/QPDS26.1_REL_AGILEX5_REFDES/axe5000_top.jic)

Open the Quartus Programmer

        $ Tools --> Programmer

Add JTAG Hardware. If the Hardware Setup has 'No hardware'

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/blaster_setup.png" width="400" hspace="20"/><br>

        $ Press the Hardware Setup button
        $ Double click USB Blaster III. Press Close

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/add_hardware.png" width="400" hspace="20"/><br>

### Flash the QSPI device

Select the A5EC008BM16A device in the topology diagram

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/select_device.png" width="400" hspace="20"/><br>

        $ Edit --> Change File. Select axe5000_top.jic
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/program_configure.png" width="400" hspace="20"/><br>


This will take up to a minute to complete.

## Run the Demo

### Open a terminal

         $ Open Tera-Term or equivalent terminal program
         $ set its baud rate to 115200
         $ Press the S1 button to configure the FPGA

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/axe5000_s1_s2.png" width="400" hspace="20"/><br>

Initially, the code displays 16 different colors on the RGB LED. Once it is complete, it reads the System ID peripheral and displays it. It is then held in a while loop forever. Press S2 to invoke the Interrupt Service Routine (ISR) to change the LED color.

<img src="https://github.com/ArrowElectronics/Agilex-5/blob/main/images/AXE5000/user_app.png" width="400" hspace="20"/><br>

## Build Instructions

[Release Contents](#release-contents)\
[Prerequisites](#prerequisites)\
[Build the Reference Design](#build-the-reference-design)

### Release Contents

#### Latest Source Code Release Contents - Branches and Commit IDs

| __Component__ | __Location__ | __Branch__ | __Tag/Commit ID__ |
| --- | --- | --- | --- |
| GHRD | [https://github.com/ArrowElectronics/refdes-agilex5](https://github.com/ArrowElectronics/refdes-agilex5) | master | [QPDS26.1_REL_GSRD_PR](https://github.com/ArrowElectronics/refdes-agilex5/releases/tag/QPDS26.1_REL_GSRD_PR)/4c386a5259ca487f4fdc80e9d7c9a404b5ec39fc |


### Prerequisites

* Host machine running Windows or Linux.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 26.1 
* Licenses : 
   * NIOS-V free license
   * CSI-2 and DSI-2 free licenses
   * Video and Vision Processing IP evaluation License
   * Synaptic Labs xSPI IP [License](https://synaptic-labs.com/trial-ip-request/) 
* Ashling RiscFree IDE for Intel FPGAs 26.1, if modifying software

## Build the Reference Design

### Open a niosv command shell. 

For Windows: Start --> Altera 26.1.xx Pro Edition --> Nios V Command Shell.

For Linux or WSL: Open a shell and then enter niosv-shell at the prompt.

### Set up the Environment

        $ sudo rm -rf agilex_3
        $ mkdir agilex_3
        $ cd agilex_3
        $ export TOP_FOLDER=`pwd`

### Clone the repository

        $ cd $TOP_FOLDER
        $ git clone https://github.com/ArrowElectronics/refdes-agilex3
        $ cd refdes-agilex5/axc3000/csi2_dsi2_refdes

### Build the Software

#### Create the User Application

Create the User BSP

        niosv-bsp \
          --create \
          --quartus-project=./quartus/axc3000_mipi_top.qpf \
          --qsys=./quartus/top_system.qsys \
          --type=hal \
          --cmd="add_section_mapping .bss niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .heap niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .rodata niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .rwdata niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .stack niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .text niosv_system_0_onchip_memory" \
          --cmd="add_section_mapping .exceptions niosv_system_0_onchip_memory" \
          ./software/mipi_bsp/settings.bsp

        niosv-bsp -g ./software/mipi_bsp/settings.bsp

Create the project

        niosv-app \
          --bsp_dir=./software/mipi_bsp \
          --app_dir=./software/mipi_app \
          --srcs=./software/mipi_app/niosv_mipi_mira220.c
          --srcs=software/mipi_app/Mira220_1200Mbps_1280x800x30fps_inits.h 




Create the project Makefile

        cmake \
          -G "Unix Makefiles" \
          -DCMAKE_BUILD_TYPE=release \
          -B software/mipi_app/build/Debug\
          -S software/mipi_app

Build the project

        cmake \
          --build software/mipi_app/build/Debug




### Build the Hardware

Compile the Quartus project

        quartus_sh --flow compile axc3000_mipi_top

The following file is created:
* agilex_3/refdes-agilex3/axc3000/AXC3000_CSI2_DSI2_26.1/output_files/axc3000_mipi_top.sof

### Create the QSPI Flash Image

        quartus_pfg \
          -c output_files/axc3000_mipi_top.sof \
          -o device=MT25QU256 -o flash_loader=A3CY100BM16AE7S -o mode=ASX4 \
          output_files/axc3000_mipi_top.jic

 

The following file is created:
* agilex_3/refdes-agilex3/axc3000/AXC3000_CSI2_DSI2_26.1/output_files/axc3000_mipi_top.jic


### Program the JIC image in the QSPI Flash

        quartus_pgm -c 1 -m jtag -o "pvbi;output_files/axc3000_mipi_top.jic@1"


<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5000-Development-Platform#table-of-contents)**  