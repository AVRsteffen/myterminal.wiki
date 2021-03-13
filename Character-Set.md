<p align="center">
### **Character Set**
</p>

The character set consists of 1024 characters. Each character is 16x20 pixels and has its own attributes such as 
* character color
* background color
* underline
* flashing, and a few more.
 
Control codes are used to change a character attribute. These are in the range from 0x00..0x1F. 
For details go here:
[Wiki/Character-Attributes](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes)
***
Complete character set
< align="center">
<img width="1024" src="https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/extended_videotex.png" alt="Complete Character Set">
</p>


In order to be able to address all characters, the character set is divided into several pages. The page to be used is called up by a control command.

***

The page to be used is stored in a register so that a control command for page selection does not have to be sent with every character. Only send the page selection control command if you want to change the page.

Control command
* Page0 -> UART send 0x13
* Page1 -> UART send 0x14
* Page2 -> UART send 0x15
* Page3 -> UART send 0x16
* Page4 -> UART send 0x17


***

## **<p align="center"> PAGE 0 </p>**

< align="center">
![Page0](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_0A.jpg)
</p>

***


## **<p align="center"> PAGE 1 </p>**
< align="center"> ![Page1](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_1A.jpg) </p>

***


## **<p align="center"> PAGE 2 </p>**
< align="center"> ![Page2](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_2A.jpg) </p>

***


## **<p align="center"> PAGE 3 </p>**
< align="center"> ![Page3](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_3A.jpg) </p>

***


## **<p align="center"> PAGE 4 </p>**
< align="center"> ![Page4](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_4A.jpg) </p>