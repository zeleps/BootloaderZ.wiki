# Under construction

This page covers all the aspects of automatic flashing of firmware on a BTT GTR 1.0 board, but could provide insights into other board implementations.

### WARNING: This page contains instructions to perform operations that can easily damage your board if not done properly. Make sure you understand what is needed, how to do it properly, and be aware of any differences between the process described below and your own version of hardware / software. PROCEED AT YOUR OWN RISK!

## 1. Setup

We start with a GTR board and a Raspberry Pi running OctoPi. We already have a USB connection between the RPi and GTR, and the intention is to control GTR's reset pin and an additional pin that will act as a trigger for booting into DFU mode, through RPi's GPIO. 

- 2 jumper wires to connect an RST pin and an input pin (lots of candidate pins) to RPi's GPIO
- 1 jumper wire to start GTR in internal bootloader mode OR and ST-Link/V2 compatible device
- [DFU-Util](https://github.com/Stefan-Schmidt/dfu-util) for flashing stuff (if using st-link, also [STM32 ST-Link Utility](https://www.st.com/en/development-tools/stsw-link004.html))
- [VSCode](https://code.visualstudio.com/) and [PlatformIO](https://docs.platformio.org/en/latest//integration/ide/vscode.html) extensions for VSCode
- If we want to connect the GTR board to a windows host in DFU mode, we'll also need Driver Install Creator Wizard from [libusbK](https://bit.ly/3gzkopp)

## 2. Research

There are two ways to flash a new bootloader to the board:

- Via internal MCU bootloader
- Using a programmer (ST-Link device) like [this one](https://www.amazon.com/Ximimark-ST-Link-Programming-Emulator-Downloader/dp/B07FCTR43B/ref=sr_1_4?keywords=st-link+v2&qid=1645017955&sprefix=st-lin%2Caps%2C226&sr=8-4). 

Let's start with the first option, which is a bit harder to perform but does not require any special hardware, just a jumper cable.

All current STM32 MCUs have an internal bootloader that can be activated under certain conditions. This bootloader provides a variety (different for each MCU) of communication protocols which allow downloading binaries anywhere within the MCU's memory space (including the internal flash). A complete guide to this mode can be found [here](https://www.st.com/resource/en/application_note/cd00167594-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf).

Since BTT GTR 1.0 has an STM32F407IGT6 MCU, the internal bootloader is activated by setting BOOT0 pin to high, and supports the DFU protocol for uploading, so we can use DFU-Util to upload Bootloader-Z. The tricky part here is that we need to set BOOT0 pin to high (that is, connect it to 3.3V) while resetting the MCU.

BigTreeTech is kind enough to share the schematic diagrams of their boards with us, and that's [where we'll start](https://github.com/bigtreetech/BIGTREETECH-GTR-V1.0/blob/master/BTT%20GTR%20V1.0/manual/GTR%20V1.0(SCH).PDF). First, we need to understand how BOOT0 is wired:

![image](https://user-images.githubusercontent.com/39417467/154294412-4e2fcc5a-981e-4cf6-9eda-f1578b85617a.png)

This tells us that, if we locate R3 on the board, we can use a jumper wire to connect the resistor's end in the red circle to 3.3V. Using the pin map, we can see where R3 is located:

![image](https://user-images.githubusercontent.com/39417467/154295045-a93890b7-b105-4e3d-bd94-74d83d0902bc.png)

To find which end is the one we need to connect to 3.3V, we must use a multimeter on the *unpowered* board to measure the resistance between each resistor's contact and the ground. We're looking for a 100KΩ resistance, so we set our multimeter accordingly, and test both R3's ends. This way, we find that the correct end to apply the voltage (which displays 100KΩ resistance) is the lower end (towards the usb connectors):

![image](https://user-images.githubusercontent.com/39417467/154296660-22283400-798e-4881-bdfb-dba0ba27d4e2.png)

The second option, requires an ST-Link programmer, which is a specialized hardware tool for programming and debugging MCU software. The ST-Link allows to access any portion of the MCU's memory space (flash, RAM, hardware registers, etc.), as well as reading the MCU's internal registers, setting code breakpoints, erasing flash memory etc. While the original ST-Link is expensive, clones are available for less than $10, and it's a good investment if you're intending to program or debug stuff on STM32 boards. The ST-Link is connected here:

![image](https://user-images.githubusercontent.com/39417467/154302363-61e27ecf-9f2c-4d6c-a673-a0c978353293.png)

Typically, you need to make a special cable to match the header's pinout, or use jumper wires to connect the ST-Link's pins to the respective pins on the board.

From that point on, you can use the STM32 ST-Link Utility (or the newer STM32 Cube Programmer, but it doesn't always work with clone devices) to write a binary file (Bootloader-Z's firmware.bin) to the MCU's flash memory.



Using a jumper wire, we connect the lower end of R3 to a 3.3V pin (in the photo, the upper left pin of the ESP8266 connector, but many other options are available, like the ST-Link header's rightmost pin, or any other pin marked as 3.3V). This needs a steady hand, since we want to avoid the jumper wire to make contact anywhere else on the board. The board must be powered up and connected to a host (PC, RPi). Keeping the pin high, we press and release the reset button (lower right) and then we remove the jumper wire. Now the board is in system memory boot mode.