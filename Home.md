# Welcome to the ECE-4180-Project-uLCD-Driver wiki! 
![The uLCD-144-G2 uLCD board from 4D Systems](https://os.mbed.com/media/uploads/4180_1/8185.png)  
The uLCD-144-G2 uLCD board from 4D Systems  

This wiki page explains how to print to the uLCD-144-G2 board from Raspberry PI Zero W through serial communications. This project is done by Yue Teng and Huang Yao.

A short description on uLCD can be found [here](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/).
The documentation on Raspberry PI can be found [here](https://www.raspberrypi.com/documentation/computers/).


## Project Idea
This project aims to provide a open-source low-cost LCD solution for the Debian-based Raspberry Pi OS. The uLCD-144-G2 uLCD board is included in the ECE 4180 parts kit, so future 4180 students can display images or graphics, or print debug messages on a uLCD board at no extra cost with our uLCD-4DGL library when developing Raspberry Pi programs.

## Pin Connections
![Pin connection](https://raw.githubusercontent.com/tyleona00/ECE-4180-Project-uLCD-Driver/main/Pics/Pin_Connection.png)  
The Pin numbering of Raspberry Pi Zero W can be found [here](https://pi4j.com/1.2/pins/model-zerow-rev1.html)

## Instructions
Before building your program:
1. Connect uLCD to Raspberry PI according to the connection above.
2. Disable serial login shell and enable serial interface by following [this instruction](https://www.abelectronics.co.uk/kb/article/1035/serial-port-setup-in-raspberry-pi-os)

To build your program:
1. Download the 


## Acknowledgment
This uLCD-4DGL library for Raspberry Pi Zero W is modified from the uLCD-4DGL [library](https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/) for mbed.