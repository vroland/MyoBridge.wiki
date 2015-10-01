
# Program Flow of the MyoBridge Firmware

This article shows how the MyoBridge Firmware works in general. Read this, if you want to modify the firmware, adapt it for another purpose or just want to understand the code. If you just want to use the firmware with the Arduino library, this article might not be for you. Basic understanding of Bluetooth Low Energy is required.

Always consider looking at the [MyoBridge Firmware Source Documentation](https://htmlpreview.github.com/?https://github.com/vroland/MyoBridge/blob/master/myobridge_firmware/Documentation/html/index.html), too!

## General Program Flow

The diagram below shows how the firmware normally runs. Note that the system state notified via the serial protocol results from the program flow described here.

![](images/wiki/program_flow_firmware.png)
