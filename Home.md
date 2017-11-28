![hackAIR](images/HackAir-200.png)
hackAIR is an open technology platform that you can use to access, collect and improve air quality information in Europe.

This wiki contains the full technical documentation for the hackAIR mobile sensor, a Bluetooth-enabled air quality sensor based on PSoC. 

If you are looking for a more user-friendly tutorial, go to [hackAIR.eu](http://www.hackair.eu). 

## The steps
- Gather materials (see shopping list)
- Assemble the sensor (see assembly guide)
- Programme the sensor (see programming guide)

## Shopping List

| Part            | Description                              |
| --------------- | ---------------------------------------- |
| PSoC BLE Module | You will need one PSoC BLE module. The boards are compatible with [CY5671](http://www.cypress.com/documentation/development-kitsboards/cy5671-proc-ble-module), to use other similar modules you will need to change the [PSoC Creator project](https://github.com/hackair-project/hackAIR-PSoC/wiki/Customize-Project) settings. |
| Dust Sensor     | One of three supported sensors sensors ([SEN0177](https://www.dfrobot.com/product-1272.html), [SDS011](https://www.aliexpress.com/store/product/nova-PM-sensor-SDS011-High-precision-laser-pm2-5-air-quality-detection-sensor-module-Super-dust/421570_32317805049.html) and [PPD42](https://www.aliexpress.com/item/Free-shipping-PM2-5-dust-sensor-PPD42NJ-PPD42NS-with-cable/32641733981.html?spm=2114.01020208.3.67.4f8hMC&ws_ab_test=searchweb0_0,searchweb201602_5_10152_10065_10151_10068_436_10136_10137_10157_10060_10138_10155_10062_10156_10154_10056_10055_10054_10059_10099_10103_10102_10096_10147_10052_10053_10142_10107_10050_10051_10084_10083_10080_10082_10081_10177_10110_10111_10112_5140012_10113_10114_10181_10183_10182_10078_10079_10073_10070_10123,searchweb201603_4,ppcSwitch_5_ppcChannel&btsid=1ca252f4-6d4f-41cc-abe8-38658d69ff2d&algo_expid=ce1fbaa3-13db-40dc-8b3c-c83181b283d0-9&algo_pvid=ce1fbaa3-13db-40dc-8b3c-c83181b283d0)). |
| USB Module      | A micro USB breakout board that will be used to power the board, you can order one [here](https://www.sparkfun.com/products/12035). |
| Jumper Wires    | You need [M/M jumper wires](https://www.sparkfun.com/products/8431) and [M/F jumper wires](https://www.sparkfun.com/products/9385). |
| Pin header      | 5-pin 2.54 male |
| USB power bank  | incl. cable | 

You will also need the following tools: 
| Part            | Description                              |
| --------------- | ---------------------------------------- |
| Programmer | You will need one [PSoC 5LP Prototyping Kit](http://export.farnell.com/cypress-semiconductor/cy8ckit-059/dev-board-psoc-5-prototyping/dp/2476010?CMP=KNC-GGR-GEN-KWL-CYPRESS_SEMICONDUCTOR&mckv=_dc\|pcrid\|149067759966\|&gclid=CKC-nq30t9ICFQqdGwod8qwNEw) in order to use the included programmer board as seen in the [programming guide](https://github.com/hackair-project/hackAIR-PSoC/wiki/Programming-Guide).  |
| Soldering equipment | A simple soldering iron and soldering tin | 

And finally you will need a Windows-based computer to programme the sensor and a smart phone to log and display sensor data.
