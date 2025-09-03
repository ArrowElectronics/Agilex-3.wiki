## Introduction

This reference design implements a Nios V/m Microcontroller. The Nios® V/m Microcontroller is a soft core processor developed by Intel based on the RISC-V instruction set. A complete portfolio of Niov V processors is available, ranging from the Nios V/c Compact Microcontroller to the Nios V/g General Purpose Processor.

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXE5000/niosv_m_bd.png" width="850" hspace="20"/><br>

For more information on the suite of Nios V processor, click on the [Nios V processor landing page](https://www.intel.com/content/www/us/en/products/details/fpga/intellectual-property/processors-peripherals/niosv.html).

## Block Diagram

The reference design includes

* Nios V/m Microcontroller
* Onchip RAM
* JTAG UART
* System ID peripheral

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXE5000/first_niosv_refdes.png" width="500" hspace="20"/><br>

### Prerequisites

* Review [Getting Started](https://github.com/ArrowElectronics/Agilex-3/wiki/Getting-Started-AXC3000)
* Host machine running Linux or Windows.
* Internet connection to download the tools and clone the repositories from github. If you are behind a firewall you will need your system administrator to enable you to get to the git trees.
* Quartus Prime Pro version 25.1.1
* Ashling RiscFree IDE for Intel FPGAs 25.1.1



### Set up the Environment

Open a shell (niosv command shell for Windows)

        $ mkdir agilex_3
        $ cd agilex_3

### Build the Quartus Reference Design

This can be built under Windows or Linux. 

Clone the repository. Open a shell (niosv command shell for Windows)

        $ cd axc3000
        $ git clone -b QPDS25.1.1_QPDS_REL_PR https://github.com/ArrowElectronics/refdes-agilex3 refdes-agilex3
        $ cd refdes-agilex3/axc3000/first_niosv_refdes

Open Quartus and load the Project located in the folder shown above

        $ File --> Open Project. Select axc3000_top.qpf

Add pin assignments

        $ View --> Console
        $ In the Tcl Console window type 'source sources/axc3000_pin_assignment.tcl' and press Enter

Compile the Quartus project

        $ Processing --> Start Compilation

The following file is created:
* agilex_3/refdes-agilex3/axc3000/first_niosv_refdes/output_files/axc3000_top.sof

## Configure the Board for the Demo

The following components are required for the demo:

* AXC3000 (TEI0181) development board,
* USB C Cable

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/TEI0131-01_0.png" width="600" hspace="20"/><br>

### Assemble the Hardware

* Plug the USB Cable into J9, the USB C connector.

## Program the FPGA configuration file

Open the Quartus Programmer

        $ Tools --> Programmer

Add JTAG Hardware. If the Hardware Setup has 'No hardware'

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/blaster_setup.png" width="500" hspace="20"/><br>

        $ Press the Hardware Setup button
        $ Double click USB Blaster III. Press Close

 <img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/add_hardware.png" width="400" hspace="20"/><br>

Detect the JTAG chain

        $ Processing --> Auto Detect

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXC3000/prog_auto_3_jtag.png" width="500" hspace="20"/><br>

Select the A3CY100BM16A device in the topology diagram
Program the device

        $ Edit --> Change File. Select output_files/axc3000_top.sof
        $ Click the 'Program/Configure' check box.
        $ Processing --> Start

This will take a few seconds to complete.


## Run the Nios V software

### Launch the Nios V command shell

        $ Windows search --> Nios V.

### Navigate to the project directory

        $ cd "agilex_3/refdes-agilex3/axc3000/first_niosv_refdes"  

### Download the Nios V ELF file

         $ niosv-download -g -r -c 1 software/app/build/Debug/app.elf

### Open a JTAG UART terminal

         $ juart-terminal

<img src="https://github.com/ArrowElectronics/Agilex-3/blob/main/images/AXE5000/niosv_hello_world_agilex5.png" width="850" hspace="20"/><br>
 
<br>  

***

**[Return - Table of Contents](https://github.com/ArrowElectronics/Agilex-3/wiki/Agilex-3-AXC3000-Development-Platform#table-of-contents)**  
