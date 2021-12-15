# Welcome to the ECE-4180-Project-uLCD-Driver wiki! 
This document intends to describe how to print words to uLCD using Raspberry PI Zero W through its Serial port. This project is done by Yue Teng and Huang Yao.

A short description on uLCD can be found [here](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/).
The documentation on Raspberry PI can be found [here](https://www.raspberrypi.com/documentation/computers/).

## Pins Connection to Raspberry PI Zero W
The Pin numbering of PI can be found [here](https://pi4j.com/1.2/pins/model-zerow-rev1.html)

[Here](https://raw.githubusercontent.com/tyleona00/ECE-4180-Project-uLCD-Driver/main/Pics/Pin_Connection.png) is the pins connection.

## Instruction on Printing Words to uLCD
1. Connect uLCD to Raspberry PI according to the connection above.
2. Open PI's serial port by following [this instruction](https://www.abelectronics.co.uk/kb/article/1035/serial-port-setup-in-raspberry-pi-os)

## Project Idea
Since Raspberry PI is another popular embedded system, we want to explore more of its functions. We know that the [mbed](https://os.mbed.com/platforms/mbed-LPC1768/) can interact with other hardware such as uLCD through its serial port. We therefore came up with the idea to write a uLCD driver for Raspberry PI through PI’s serial (UART) port, so that a simple printf() can print words onto the uLCD instead of the console in the IDE.

## Acknowledgment
This project is largely based on the uLCD [library](https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/) for mbed.