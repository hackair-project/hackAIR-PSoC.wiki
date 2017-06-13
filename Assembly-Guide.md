## Assembly Instructions without base PCB (Only for SEN0177, SDS011 and PPD42)

### 1. Parts list 
To make your own BLE sensor node, you will need the following items:

| Part            | Description                              |
| --------------- | ---------------------------------------- |
| PSoC BLE Module | You will need one PSoC BLE module. The boards are compatible with [CY5671](http://www.cypress.com/documentation/development-kitsboards/cy5671-proc-ble-module), to use other similar modules you will need to change the [PSoC Creator project](https://github.com/hackair-project/hackAIR-PSoC/wiki/Customize-Project) settings. |
| Dust Sensor     | One of three supported sensors sensors ([SEN0177](https://www.dfrobot.com/product-1272.html), [SDS011](https://www.aliexpress.com/store/product/nova-PM-sensor-SDS011-High-precision-laser-pm2-5-air-quality-detection-sensor-module-Super-dust/421570_32317805049.html) and [PPD42](https://www.aliexpress.com/item/Free-shipping-PM2-5-dust-sensor-PPD42NJ-PPD42NS-with-cable/32641733981.html?spm=2114.01020208.3.67.4f8hMC&ws_ab_test=searchweb0_0,searchweb201602_5_10152_10065_10151_10068_436_10136_10137_10157_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10147_10052_10053_10142_10107_10050_10051_10084_10083_10080_10082_10081_10177_10110_10111_10112_5140012_10113_10114_10181_10183_10182_10078_10079_10073_10070_10123,searchweb201603_4,ppcSwitch_5_ppcChannel&btsid=1ca252f4-6d4f-41cc-abe8-38658d69ff2d&algo_expid=ce1fbaa3-13db-40dc-8b3c-c83181b283d0-9&algo_pvid=ce1fbaa3-13db-40dc-8b3c-c83181b283d0)). |
| USB Module      | A micro USB breakout board that will be used to power the board, you can order one [here](https://www.sparkfun.com/products/12035). |
| Jumper Wires    | You need [M/M jumper wires](https://www.sparkfun.com/products/8431) and [M/F jumper wires](https://www.sparkfun.com/products/9385). |

After gathering the above follow the next steps to assemble your node.

### 2. Soldering the micro-USB module
Use two M/M jumper wires to solder the micro-USB module to the PSoC BLE module as seen below:

[[ images/assembly/No-board/micro-USB.png ]]


### 3. Connecting the sensor
Use three M/F jumper wires to connect the sensor to the PSoC BLE module as seen below for each sensor:

- ##### SEN0177
[[ images/assembly/No-board/SEN0177.png ]]


- ##### SDS011
[[ images/assembly/No-board/SDS011.jpg ]]


- ##### PPD42
[[ images/assembly/No-board/PPD42.jpg ]]

