### **Charter Set**

The character set consists of 1024 characters. Each character is 16x20 pixels and has its own attributes such as 
* character color
* background color
* underline
* flashing, and a few more.
 
Control codes are used to change a character attribute. These are in the range from 0x00..0x1F.

Complete character set
![Comlete character set](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/extended_videotex.png)

In order to be able to address all characters, the character set is divided into several pages. The page to be used is called up by a control command.

## **PAGE 0**
***
![Page0](https://github.com/AVRsteffen/myterminal/blob/tft_640x480/Wiki/Page_0A.jpg)
