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
![Comlete character set](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/extended_videotex.png)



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

## **PAGE 0**

![Page0](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_0A.jpg)

***


## **PAGE 1**

![Page1](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_1A.jpg)

***


## **PAGE 2**

![Page2](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_2A.jpg)

***


## **PAGE 3**

![Page3](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_3A.jpg)

***


## **PAGE 4**

![Page4](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_4A.jpg)
