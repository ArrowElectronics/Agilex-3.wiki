# AXC3000 MIPI DSI & AI


## 1  Introduction

This project demonstrates the MIPI DSI-2 video output path to a DSI LCD panel. Video data
is created internally, deposited in the hyperRAM video frame buffer, and travels through a
minimal set of Video and Vision Processing IP Suite components to the display.

### 1.1  Hardware and Software needs

**Figure 1-1 : Block Diagram**

There are a few hardware items required to use this reference design successfully:

- AXC3000 Evaluation Board with a USB-C cable.

- Trenz TEC0278-01 CRUVI-HS to MIPI CS2/DSI2 adapter.

- 

15-pin FFC cable used with Raspberry Pi cameras/displays.

- Waveshare 8” DSI LCD panel.

- Quartus Prime Pro 26.1 with free Agilex-3 license.

- Synaptic Labs, or other hyperRAM Controller

- Quartus Prime Pro 26.1, with NIOS-V and MIPI CSI free licenses.



### 1.2  Demo Description

This demo does not use any cameras for video content. Instead, the frame buffer is pre-
initialized by the NIOS-V to paint the left half of the LCD screen in Black and the right half
in White.

A few on-screen touch buttons and text boxes are used to interact with the user using the
touch screen feature.

The user draws a digit between 0 and 9, with their finger, on the left half of the screen. The
written pattern is drawn (written in the frame buffer) on the black portion of the screen,
then the user presses on the “ONEWARE” touch button to initiate the small MNIST engine
(one_ai_module) created using the One-Ware AI tools, to identify the hand-written digit
and displays a digital equivalent of what it identified on the white side of the screen. The
one-ware engine also reports the probability level (0-127) of what it identified via text box.

**Figure 1-2 : Demo LCD Display**

To see how the MNIST engine was created, refer to the Altera Workshops under
axc3000/OneWare_AI_lab.

The one_ai_module operates on a frame buffer of 128x128, so the NIOS-V copies the left
side of the video frame buffer (320x400) and scales it into a 128x128 onchip memory
buffer to be acted on by the MNIST engine.


## 2  System Architecture

The project has 3 main subsystems. The clock_system which handles clock generation and
reset functions, the niosv_system_0 which has the NIOS-V processor and few peripherals
to drive the demo, and the mipi_system_0 which has the video components used in driving
the DSI LCD panel.

**Figure 2-1: System Architecture Block Diagram**

### 2.1.1  Clock sub-system

This sub-system adds the PLL and Reset logic.


**Figure 2-2: Clock/Reset block diagram**

Reset Release is a mandatory module in any Agilex-3. It ensures that the FPGA enters User
mode after all sectors have been configured. The Reset Controller merges the external
active-low input and the Reset Release resets and forwards them to the Reset Extender
which has a configurable period for how long the final system reset is asserted for.

### 2.2  MIPI DSI sub-system

The AXC3000 evaluation kit has a 256Mb hyperRAM device for data storage. It is used to
implement the video frame buffer. The video output path starts with the Video Frame
Readers which pull the image data from the hyperRAM frame buffer and passes to a Scaler
which resizes the image to fill the LCD display, then a Mixer which overlays other items
onto the background image. After the Mixer, it goes through a Protocol Converter to
prepare the streaming axi4 to be “full” variant due to the DSI2 IP requirement, then gets to
the DSI2 module which contains a video timing generator that produces timing for a
1280x800 @60fps video format which goes to the DPHY to be output to the DSI LCD
display.

The NIOS-V CPU is used to initialize most of the forementioned modules. The initialization
will be explained in detail, later.

In addition to all of the video elements in this design, the touch screen feature of the LCD
panel is being used for user interaction.

**Figure 2-3 : MIPI DSI Video Output Path**

The “evaluation” version of the hyperRAM IP maxes out when using an image format of
640x480, so a format that correspond to half of the horizontal and half of the vertical
(640x400) LCD panel resolution was chosen to be in the video frame buffer.

### 2.2.1  Video Frame Reader (VFR)

The Video Frame Reader (VFR) pulls RGB888 video data from the frame buffer. In this
design, the frame buffer has been pre-initialized to be black on the left and white on the
right. The video data in the hyperRAM fame buffer is accessed via the Synaptic Labs xSPI
Multiple Bus Memory Controller (xSPI-MBMC).

The NIOS-V initializes it to be aware of the video width, height, number of buffers it can
access, inter-line offset, and the start address of the memory-mapped frame buffer.

### 2.2.2  Scaler

Due to the condensed video frame buffer size, RGB data needs to be scaled up by a factor
of 2 in both dimensions. i.e. 640x400 -> 1280x800. 1280x800 is the full LCD panel
resolution. The Scaler input and output resolution are programmed by the NIOS-V.

### 2.2.3  Mixer

The Mixer has 8 input sources which can be mixed together to draw on the LCD screen.
Input 0 is the default video stream, which we call the background. After each handwriting
event, the buffer gets altered, so the user can press the “CLEAR SCREEN” on-screen touch
button to re-initialize the frame buffer to it black and white halves.

Input 1 is a Test Pattern Generator that gets initialized by the NIOS-V to generate 8 color
bars filling the entire screen, on demand, from a user input into a terminal emulator.

Input 2 is a custom Verilog module (bl_button_160x100_0) that draws a 160x100 pixel
“BACKLIGHT” button, allowing the user to increase/decrease LCD backlighting. in2 is
always on. Its start coordinates are programmed by the NIOS-V.

Input 3 is a custom Verilog module (clear_screen_160x100) that draws a 160x100 pixel
“CLEAR SCREEN” button, allowing the user to restore the original black/white content of
the frame buffer. in3 is always on. Its start coordinates are programmed by the NIOS-V.

Input 4 is a custom Verilog module (oneware_160x100) that draws a 160x100 pixel
“ONEWARE” button, allowing the user to start the One-ware MNIST AI engine to identify
the handwriting, then the NIOS-V uses that output to select a digit to have input 7 draw on
the right-hand side of the LCD panel. in4 is only active after the ONEWARE button is
pressed. Clearing the screen turns in7 off.

Input 5 is a VVP Text Box IP block that is created as 32 characters by 4 lines, using Font
size 7. It is used to write the probability of the recognized digit on the bottom right side of
the screen. Its start coordinates and contents are programmed by the NIOS-V.

Input 6 is a VVP Text Box IP block that is created as 64 characters by 1 line, using Font size
7. It is used to label the 2 screen halves at the top of the display region. Its start
coordinates and contents are programmed by the NIOS-V.

Input 7 is a custom Verilog module (digit_textbox_tpg_0) that draws a 320x400 pixel digit
(7-segment), having a line thickness of 60 pixels. When enabled by the NIOS-V, it occupied
the entire white side of the screen. Alpha blending is used such that only the digits
segments are visible on top of the white background.

The Mixer is operated in “Lite” variant because the custom IP blocks feeding its inputs do
not pass any control data over the streaming interface.

### 2.2.4  Protocol Converter

Since the Mixer is being operated in “Lite” variant and the DSI2 IP expects “full” variant
streaming data, the Protocol Converter IP does this.

The NIOS-V initializes it with the frame width and height values.

### 2.2.5  MIPI DSI-2

The mipi_dsi2 module is configured for 24-bit RGB data, with 1280 pixels per line, and
CRC/ECC insertion. It has a video timing engine which is manually configured as seen in the
**figure below, to generate 1280x800 @60fps.**

The mipi_dsi2 does not get any further initialization by the NIOS-V.

**Figure 2-4 : DSI-2 Video Timing Settings**

Other calculations are done as follows:

60fps = 16.667 ms/frame

Allowing 928 lines/frame for a 800-line image

Clock freq = MIPI_data_rate/(PPI_width/2) = 1000x106/(16/2)=125MHz

HTOTAL=(clock_freq*PIP)/(frame_rate_hz*VTOTAL) = (125x106*1)/(60*928) = 2245

HB_END = HTOTAL – HACTIVE = 2245 – 1280 = 965

V1S_VSTART = 40

V1S_VEND = 88

V1B_END = 128

HS_START = 156

HS_END = 176

V1S_HSTART = Align with HS_START = 156

V1S_HEND = Align with HS_START = 156

VTOTAL = VACTIVE + V1S_VEND = 800 + 128 = 928



### 2.3  NIOS-V sub-system

The niosv_system holds the NIOS-V /m variant soft processor, along with a few
peripherals.

These peripherals are:

**Figure 2-5: NIOS-V sub-system Block Diagram**

onchip_memory : This is 96KB onchip SRAM, made up of M20K memory blocks, to hold
NIOS-V execution code.,

jtag_master : This module allows the user to access peripherals on the NIOS-V bus via the
System Console tool which uses TCL commands to perform debugging.

sysid : This is a 32-bit user-programmable register. The NIOS-V code parses it and displays
it content on a terminal (via the lw_uart). It is programmed with 0xAC302610. The “AC3” is
for Agilex-3 AXC3000, “02610” is for Quartus version 26.1.0.

camera_i2c : This module drives the I2C connected to the CRUVI-HS via the TEC0278-01
MIPI adapter. It is used to initialize the DSI LCD panel.

lw_uart : This module is used for the stdin and stdout of the C-code running on the NIOS-V
processor.

rti_100ms : This interval timer is used to generate periodic interrupts for the processor to
to query the status of the touch screen controller. It is initialized by default to 100ms but
the processor code speeds it up to provide more finger touch points as the user draws on
the screen.

pio_led : This 3-bit output I/O drives the RGB LED to indicate the status.

Oneware_pulse_mipi :This 1-bit output I/O drives the One Ware AI module to initiate
inference.

irq_bridge : This bridge allows the passing of an interrupt from the video frame writer in
the mipi_system.

niosv_mm_bridge : This module exports the NIOS-V bus to outside sub-systems, the
mipi_system.


## 3  Software consideration

Every processor-based design needs a Board Support Package (BSP) which holds the
hardware characteristics.

### 3.1  Create a BSP

The BSP steps are done in Platform Designer with the top_system open.

In Platform Designer, Click File-> New BSP...

In the New Platform Designer BSP window, navigate to the application folder
../software/mipi_bsp and enter the File Name of settings.bsp, then click Create.

**Figure 3-1: Create BSP step 1**

In the larger window (Create New BSP), click the
navigate to the top_system.qsys and double-click on it to select it.

for the System file (.qsys, .ip) and

Click Create.

This will open the BSP Editor view on the right-hand side of the Platform Designer window.

**Figure 3-2: Create BSP step 2**

### 3.1.1  Generate BSP

Now that the BSP has been created, it needs to be Generated. Click the Generate BSP
button in the lower right corner.

Click the Generate BSP button. This action should complete with no errors. It creates the
HAL layer files and other files needed by the software tools.

**Figure 3-3: Generate BSP**


### 3.2  Build software project using Ashling RiscFree IDE for Altera

FPGA

### 3.2.1  Create Application Project

Before the Ashling RiscFree software tool can be used, the appropriate files need to be
generated from the BSP, for a CMake flow.

Open a Nios V Command shell (Quartus Prime Pro 26.1) from the Quartus Windows
Programs menu and change directory to the project’s folder, then execute the command :
niosv-app --bsp_dir=software/mipi_bsp --app_dir=software/mipi_app -
s=software/mipi_app/niosv_dsi_touch.c
to generate the CMake application file CMakeLists.txt.

### 3.2.2  Generate CMake files

In the Project directory, execute the following command to generate the CMAke files
needed to build the project.

cmake  -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug  -B
software/mipi_app/build/Debug  -S software/mipi_app

### 3.2.3  Build the Project

Building (compile) the project is done by executing the command cmake --build
software/mipi_app/build/Debug

If there are no errors, this will create the ELF file and the HEX file which is used the initialize
the onchip_memory for the NIOS-V to execute from.

### 3.2.4  Merge the .hex file into the .sof

If the hardware project is already compiled, and a .sof file is present, the .hex file
“../software/mipi_app/build/Debug/niosv_system_0_onchip_memory.hex” needs to be
incorporated into it, which goes into the onchip_memory for NIOS-V to execute.

The .hex file is normally absorbed at Synthesis time.

### 3.2.4.1  Update memory initialization file (HEX file into SOF)

From the Quartus menu bar, execute Processing → Update Memory Initialization File.

**Figure 3-4 : Update Memory Initialization File**



After this process is done, re-run the Assembler compile step by executing
Processing→Start→Start Assembler. Answer Yes, when prompted to start the process.

**Figure 3-5 : re-run Assembler**


## 4  Validate the Design

To validate the design, the AXC3000 board is connected to the DSI LCD panel via the
CRUVI adapter as shown below. The AXC3000 board gets a 5V input from the LCD panel.
The USB-C connector on the AXC3000 is only used for configuring the FPGA and a user
interface via a COM port.

**Figure 4-1 : Connected Hardware**

- Insert the TEC0278-01 CRUVI adapter into the AXC3000 receptacle and tighten the
provided screw.

- Connect the 5V and GND header on the DSI LCD panel to the 5V and GND terminals
present on the MKR connector of the AXC3000. A 4-pin single-row header needs to
be soldered by the user, in order for this connection to be possible.


- Connect a USB-C to USB-C cable to the USB-C connector on the DSI LCD panel.

- Connect a 15-pin FFC cable between the Display connector of the TEC0278-01 and

the LCD panel.

> Note: Ensure that the FFC conductors face away from the black tab the secures it in
the connector.

### 4.1  Run the Demo

All the user need to do is plug the USB-C cable into a 5V power source.
