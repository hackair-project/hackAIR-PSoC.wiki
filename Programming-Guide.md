## Programming instructions

### 1. Prepare the programmer module
Take your [PSoC 5LP Prototyping Kit](http://export.farnell.com/cypress-semiconductor/cy8ckit-059/dev-board-psoc-5-prototyping/dp/2476010?CMP=KNC-GGR-GEN-KWL-CYPRESS_SEMICONDUCTOR&mckv=_dc|pcrid|149067759966|&gclid=CKC-nq30t9ICFQqdGwod8qwNEw) and proceed to detach the programmer module by breaking at the indicated area.

[[ images/psoc5prot.jpg ]]

### 2. Connect the device
Solder a 5-pin header facing upward on the programmer board and connect to the Bluetooth module as seen below.

[[ images/CY5671_Prog.png ]]

| Connect Module | Connect USB |
| ---  | --- |
| [[ images/miniprog_connect.jpg ]] | [[ images/miniprog_usb.jpg ]] |

### 3. Install PSoC Programmer
Download the installer from [here](http://www.cypress.com/documentation/software-and-drivers/psoc-programmer-3245) and run on any Windows computer.

### 4. Programme the device with the proper .hex file
You can find the .hex file for your sensor in the [repository](https://github.com/hackair-project/hackAIR-PSoC).

Browse to the file by clicking the open button.

[[ images/psocprog.PNG ]]

Upload to the device using the program button.

[[ images/psocprogprog.PNG ]]

### 5. Measure air quality
Now you can disconnect your sensor from the programmer and the computer. Power it up with your USB power bank and 