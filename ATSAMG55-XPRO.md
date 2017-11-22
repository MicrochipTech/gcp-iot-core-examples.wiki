### Fan Controller Example
<img src="images/samg555_fan_control_example.png" height="300">

#### Configuration [SAMG665](https://github.com/MicrochipTech/gcp-iot-core-examples/tree/master/boards/samg55)

Uses these ASF modules

* WINC1500 Driver
* RTC Driver
* TC Driver
* USB-HID
* UART (to EDBG CDC bridge)

#### Known Issues

ASF Version 3.35.1 does not completely address the SAMG55 multiplexing details and this project includes changes to ASF files that may be overwritten if changes are made using the ASF wizard. If the example stops working after changes are made in the ASF wizard check if ASF/sam/boards/samg55_xplained_pro files were modified from the repo copy.