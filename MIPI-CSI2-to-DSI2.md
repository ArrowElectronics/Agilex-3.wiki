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

## Theory of Operation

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
* ams OSRAM Mira220 camera
* Waveshare 8" 1280x800 DSI LCD display

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/csi2_dsi2.png" width="700" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into the LCD display USB-C port
* Connect jumper wires between to LCD 5V/GND header pins
* Connect 15-pin FPC to the LCD panel with conductors facing up 
* Plug the USB Cable into the LCD display USB-C port

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/dsi_wires.png" width="500" hspace="20"/><br>

* Connect jumper wires to the AXC3000 5V/GND MKR header pins

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/axc3000_wires.png" width="300" hspace="20"/><br>

* Connect 15-pin FPC to the LCD panel with conductors facing up 


* Connect the Mira220 camera to CRUVI adapter TEI0278 "Camera" connector via 15-pin FPC

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/csi2_dsi2.png" width="700" hspace="20"/><br>

* Connect the LCD Panel to the CRUVI adapter TEI0278 "Display" connector via 15-pin FPC

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/CSI2_DSI2/csi2_dsi2.png" width="700" hspace="20"/><br>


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
* Quartus Prime Pro version 26.1 (with NIOS-V license)
* Ashling RiscFree IDE for Intel FPGAs 26.1, if modifying software
* Synaptic Labs xSPI IP [License](https://synaptic-labs.com/trial-ip-request/)

## Build the Reference Design

### Open a niosv shell. 

For Windows: Start --> Altera 26.1.xx Pro Edition --> Nios V Command Shell.

For Linux or WSL: Open a shell and then enter niosv-shell at the prompt.

### Set up the Environment

        $ sudo rm -rf agilex_5
        $ mkdir agilex_5
        $ cd agilex_5
        $ export TOP_FOLDER=`pwd`

### Clone the repository

        $ cd $TOP_FOLDER
        $ git clone https://github.com/ArrowElectronics/refdes-agilex5
        $ cd refdes-agilex5/axe5000/niosv_qspi_hyperram_refdes

### Build the Software

#### Create the User Application

Create the User BSP

        niosv-bsp \
          --create \
          --qsys=./quartus/top_system.qsys \
          --quartus-project=./quartus/falcon_mipi_pip.qpf \
          --type=hal \
          ./software/mipi_bsp/settings.bsp

Create the project

        niosv-app\
          --bsp_dir=software/mipi_bsp\
          --app_dir=software/mipi_app\
          --srcs=software/mipi_app/niosv_mipi_mira220.c\
          --srcs=software/mipi_app/Mira220_setup.h 


Create the project Makefile

        cmake \
          -G "Unix Makefiles" \
          -DCMAKE_BUILD_TYPE=Debug\
          -B software/mipi_app/build/Debug\
          -S software/mipi_app

Build the project

        cmake \
          --build software/mipi_app/build/Debug




### Build the Hardware

Compile the Quartus project

        quartus_sh --flow compile quartus/falcon_mipi_pip

The following file is created:
* agilex_5/refdes-agilex5/axe5_falcon/falcon_mipi_pip_26.1/output_files/falcon_mipi_pip.sof

### Create the QSPI Flash Image

        quartus_pfg -c quartus/output_files/falcon_mipi_pip.sof quartus/output_files/falcon_mipi_pip.jic -o device=MT25QU256 -o flash_loader=A5EE013BB23BE6SCS -o mode=ASX4
 

The following file is created:
* agilex_5/refdes-agilex5/axe5_falcon/falcon_mipi_pip_26.1/output_files/falcon_mipi_pip.jic

<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-5/wiki/Agilex-5-E-Series-AXE5000-Development-Platform#table-of-contents)**  