

## Introduction

This reference design uses only FPGA fabric resources. A differential 25MHz clock drives a PLL. The PLL generates a 2 MHz output clock from the 25 MHz input clock. This is used to clock a 24-bit binary counter. The three most significant bits of the counter are connected to the red, green, and blue LEDs of the RGB_LED. The LED will cycle through eight colors, with RED being the longest since it is connected to the most significant bit of the counter.
If you press the USER_BTN push button, the design will be held in reset and the LED colors will stop changing. Changing the position of DIP_SW[0] will reverse the direction of the colors since the count is down instead of up.

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXE5000/block_diagram_axe5000v1.png" width="900" hspace="20"/><br>

### Prerequisites

* Review [Getting Started](https://github.com/ArrowElectronics/Agilex-3/wiki/Getting-Started-AXC3000)
* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 25.1

### Set up the Environment

Open a shell (niosv command shell for Windows)

        $ mkdir agilex_3
        $ cd agilex_3

### Build the Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ git clone -b QPDS25.1_QPDS_REL_PR https://github.com/ArrowElectronics/refdes-agilex3 refdes-agilex3
        $ cd refdes-agilex3/axc3000/first_agilex3_refdes

Open Quartus and load the Project located in the folder shown above

        $ File --> Open Project. Select axc3000_top.qpf

Add pin assignments

        $ View --> Console
        $ In the Tcl Console window type 'source sources/axc3000_pin_assignment.tcl' and press Enter

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* agilex_3/refdes-agilex3/axc3000/first_agilex3_refdes/output_files/axc3000_top.sof

## Configure the Board for the Demo

The following components are required for the demo:

* AXC3000 (TEI0181) development board,
* USB C Cable

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/TEI0131-01_0.png" width="400" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into J9, the USB C connector.

## Program the FPGA configuration file

Open the Quartus Programmer

        $ Tools --> Programmer

Add JTAG Hardware. If the Hardware Setup has 'No hardware' status

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/add_hardware.png" width="500" hspace="20"/><br>

        $ Press the Hardware Setup button
        $ Double click USB Blaster III. Press Close

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/blaster_setup.png" width="400" hspace="20"/><br>

Detect the JTAG chain

        $ Processing --> Auto Detect

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/promo3/prog_auto_2_jtag.png" width="400" hspace="20"/><br>

Select the A3CY100BM16AE7S device in the topology diagram

Program the device

        $ Edit --> Change File. Select output_files/axc3000_top.sof
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

This will take a few seconds to complete.


## Run the demo

The RGB_LED will begin cycling through Red --> Green --> Blue after downloading the sof file. Press the USER_BTN button to reset the logic and move the DIP_SW[0] position to reverse the count direction. 

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/axe5000_assembly.png" width="600" hspace="20"/><br>

