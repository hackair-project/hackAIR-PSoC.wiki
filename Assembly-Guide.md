## Assembly Instructions without base PCB (Only for SEN0177, SDS011 and PPD42)

### 1. Parts list 
To make your own BLE sensor node, you will need the following items:

| Part            | Description                              |
| --------------- | ---------------------------------------- |
| PSoC BLE Module | You will need one PSoC BLE module. The boards are compatible [CY5671](http://www.cypress.com/documentation/development-kitsboards/cy5671-proc-ble-module), to use other similar modules you will need to change the [PSoC Creator project](https://github.com/hackair-project/hackAIR-PSoC/wiki/Customize-Project) settings. |
| Dust Sensor     | One of three supported sensors sensors ([SEN0177](), [SDS011]() and [PPD42]()). |
| USB Module      | A micro USB breakout board that will be used to power the board, you can order one [here](https://www.sparkfun.com/products/12035). |
| Jumper Wires    | You need  two [M/M jumper wires](https://www.sparkfun.com/products/8431) and three [M/F jumper wires](https://www.sparkfun.com/products/9385). |

After gathering the above follow the next steps to assemble your node.

### 2. Soldering the micro-USB module
Use two M/M jumper wires to solder the micro-USB module to the PSoC BLE module as seen below:


### 3. Connecting the sensor
Use three M/F jumper wires to connect the sensor to the PSoC BLE module as seen below for each sensor:

- ##### SEN0177


- ##### SDS011



- ##### PPD42


