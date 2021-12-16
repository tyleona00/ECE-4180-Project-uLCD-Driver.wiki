## uLCD Driver for Raspberry Pi
![The uLCD-144-G2 uLCD board from 4D Systems](https://os.mbed.com/media/uploads/4180_1/8185.png)  
The uLCD-144-G2 uLCD board from 4D Systems  

This wiki page explains how to print to the uLCD-144-G2 board from Raspberry Pi Zero W through serial communications. This project is done by Yue Teng and Huang Yao.

A short description on uLCD can be found [here](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/).
The documentation on Raspberry PI can be found [here](https://www.raspberrypi.com/documentation/computers/).


## Project Idea
This project aims to provide a open-source low-cost LCD solution for the Debian-based Raspberry Pi OS. The uLCD-144-G2 uLCD board is included in the ECE 4180 parts kit, so future 4180 students can display images or graphics, or print debug messages on a uLCD board at no extra cost with our uLCD-4DGL library when developing Raspberry Pi programs. This library uses the mini UART on Raspberry Pi Zero W for serial communication with the uLCD board.

## Pin Connections
![Pin connection](https://raw.githubusercontent.com/tyleona00/ECE-4180-Project-uLCD-Driver/main/Pics/Pin_Connection.png)  
The Pin numbering of Raspberry Pi Zero W can be found [here](https://pi4j.com/1.2/pins/model-zerow-rev1.html)

## Instructions
To use this library:
1. Download uLCD_4DGL.h, uLCD_4DGL_Graphics.cpp, uLCD_4DGL_Media.cpp, uLCD_4DGL_Text.cpp, and uLCD_4DGL_main.cpp to your work directory.
2. Include "uLCD_4DGL.h" in your .c/.cpp file.

Before building your program:
1. Connect uLCD to Raspberry PI according to the connection above.
2. Disable serial login shell and enable serial interface by following [this instruction](https://www.abelectronics.co.uk/kb/article/1035/serial-port-setup-in-raspberry-pi-os).

To build and execute your program:
1. Change directory to your work directory in terminal.
2. Compile your program with "gcc -Wall -pthread -o main *.cpp -lpigpio -lrt" for C or "g++ -Wall -pthread -o main *.cpp -lpigpio -lrt" for C++.
3. Execute with "sudo ./main".

## Helloworld Demo
![Helloworld](https://github.com/tyleona00/ECE-4180-Project-uLCD-Driver/blob/main/Pics/Helloworld.jpg)  
Prints "helloworld" to uLCD in 2x font. Demo code can be found [here](https://github.com/tyleona00/ECE-4180-Project-uLCD-Driver/blob/main/HelloWorld.cpp).

## Graphics and Image Demo
[Link to demo video](https://youtu.be/25nRmoWS9jM)  
In this demo, the baud rate is increased to 115200, which is the highest value that the library currently supports. Then, it prints "helloworld" in 2x font as well as some basic graphics. Finally, it loads an image on the uLCD. Please refer to this [tutorial](https://docs.4dsystems.com.au/app-note/4D-AN-00085) for loading images from the uSD card mounted to the display. Demo code can be found [here](https://github.com/tyleona00/ECE-4180-Project-uLCD-Driver/blob/main/main.cpp).  

## Acknowledgment
This uLCD-4DGL library for Raspberry Pi Zero W is modified from the uLCD-4DGL [library](https://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/) for mbed.
