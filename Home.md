# **Welcome to the MyTerminal wiki!**
<p allign="center">
<img width="1024"; src="https://github.com/AVRsteffen/myterminal/blob/TFT_640x480_NEC/Wiki/Display_Test_NEC_01.jpg" alt="Display">
</p>

MyTerminal is a serial terminal implemented on an Anlogic EG4S20BG256 FPGA. It works like a Text display controller with one embedded extended 16x20 pixel character Font. This font containss 1024 characters which are divided into 5 pages. In addition, there are 16 different 16x20 pixel patterns that can be linked with the logical AND, OR or XOR characters.
Each character and pattern has its own attribute which can be set beforehand. One attribute of this is one of the 16 foreground and background colors.
There is a blinking cursor that moves with the text coordinates. This can be made visible or invisible. There are control codes to call up functions or set attributes of the characters / patterns.

Communication with the terminal takes place via CTS flow-controlled serial UART in 8N1 mode.

## **Branches**
> * [master](https://github.com/AVRsteffen/myterminal/tree/master) for 1280x1024 **VGA** Monitors; **80 Colums x 51 Rows**
> * [TFT_640x480_NEC](https://github.com/AVRsteffen/myterminal/tree/TFT_640x480_NEC) for **TFT** Displays with 640x480 RGB pixel; **40 Colums x 24 Rows**

***

1. **[Character Attributes](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes)**
> * [Colors](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Colors)
> * [Underline](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Underline)
> * [Blink](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Blink)
> * [Highlight](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Highlight)
> * [Reverse](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Reverse)
> * [Character Size](https://github.com/AVRsteffen/myterminal/wiki/Character-Attributes#Character_Size)
2. **[Character Set](https://github.com/AVRsteffen/myterminal/wiki/Character-Set)**
> * [Character Page0](https://github.com/AVRsteffen/myterminal/wiki/Character-Set#-page-0-)
> * [Character Page1](https://github.com/AVRsteffen/myterminal/wiki/Character-Set#-page-1-)
> * [Character Page2](https://github.com/AVRsteffen/myterminal/wiki/Character-Set#-page-2-)
> * [Character Page3](https://github.com/AVRsteffen/myterminal/wiki/Character-Set#-page-3-)
> * [Character Page4](https://github.com/AVRsteffen/myterminal/wiki/Character-Set#-page-4-)
3. **[Cursor](https://github.com/AVRsteffen/myterminal/wiki/Cursor)**
> * [Visibility](https://github.com/AVRsteffen/myterminal/wiki/Cursor#visibility)
> * [Movement](https://github.com/AVRsteffen/myterminal/wiki/Cursor#movement)
> * [Direct Adressing](https://github.com/AVRsteffen/myterminal/wiki/Cursor#direct-addressing)
4. **[Display Functions](https://github.com/AVRsteffen/myterminal/wiki/Display-Functions)**
5. **[Text Position](https://github.com/AVRsteffen/myterminal/wiki/Text-Position)**
6. **[Schematic](https://github.com/AVRsteffen/myterminal/wiki/Schematic)**

***

# **Developers Area**
### **The 32bit register Cell of Attribute:**

**Composition**
![](https://github.com/AVRsteffen/myterminal/blob/master/doc/character_attributes.png)



