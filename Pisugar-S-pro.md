![1626444088_1_.jpg](https://i.loli.net/2021/07/17/J9rpKcwdjoPXugZ.png)

We have always wanted to make a real UPS, So PiSugar S Plus was launched.

PiSugar S Plus is the same as PiSugar 2 pro for Raspberry Pi 2/3A/3B/3B+/4B. But the function is less and simple than PiSugar 2 pro.
![.2..JPG](https://i.loli.net/2021/06/18/8RmqKXl9TSYEwtd.jpg)

### ********************Hardware SPECS********************
# 
* PowerIC: Injoince IP5312
* Type-c: charging port, with E-mark support
* MicroUSB: charging port
* PH2.0 Battery Plug
* Power Switch & Turbo Switch
![](https://i.loli.net/2021/06/18/fMsuxLTrcWO4Bto.jpg)

### ****************************************Features****************************************
# 
* Simple Installation: PiSugar style, power from the back!
* Battery Plug: You can switch lithium battery by your own
* 3A Battery Output (Max 6A in Turbo Mode): meet the requirement of rpi 4B and more power consuming scenarios
* GPIO button: It can trigger the device to turn on when it is turned off, and it can be used as a custom button after turning on (when the automatic power-on function is turned off)

### ********************************Hardware Installation********************************
# 
1. Turn the power switch to off
1. Attach pi-zero's back to the pin side of PiSugar2 Pro
1. Tighten the four screws (M2.5) from the pi-side
1. Turn on the power switch and enjoy!

### ****************************************************Jumper****************************************************
# 
********Connect the jumper cap********
* Turn on the external power supply: SCL pin is low level.If the Raspberry Pi is turned off, the system will wake up. If the Raspberry Pi is turned on, the external power supply can be obtained by detecting the level. Since SCL is low during the existence of external power supply, I2C communication cannot be used.
* External power supply is not connected: SCL pin is high. If you press the button, the SCL pin can be triggered to low level. If the Raspberry Pi is in the shutdown state, the system will wake up.

********Do not connect the jumper cap********

Whether the external power supply is connected or not does not affect the SCL pin.
Pressing the button will trigger SCL to low level, and if the Raspberry Pi is off, it will wake up the system. If the Raspberry Pi is turned on, it can be used as a custom button. Because SCL is not continuously pulled down, I2C functions normally.


### ********************Charging (Same as PiSugar2)********************
# 
Please use PiSugar's type-c or micro USB port for charging. 

### ********************Notice********************
# 
Pisugar S pro use I2C SCL gpio to startup the RaspberryPi system, so the automatic startup function and the custom button cannot be used together with I2C communication

### ********************Documents********************
# 
Please refer to: https://github.com/PiSugar/pisugar-documents