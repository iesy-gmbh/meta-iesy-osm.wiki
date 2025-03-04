# meta-iesy-osm

Yocto BSP Layer providing support for [iesy Open Standard Module](https://www.iesy.com/en/products/modules/open-standard-module).

### Supported configurations

| Evaluation Kit | Revision | Machine | Documentation | supported Yocto Release |
| ------ | ------ | ------ | ------ | ------ |
| iesy RPX30 EVA-MI | V1.01 | iesy-rpx30-eva-mi-v1 | [Quick Start Guide](https://upload.iesy.com/s/fyMaoaQtRfPoxXC), [Errata Sheet](https://upload.iesy.com/s/gSCFCQgeFAsLyeb), [User Manual](https://upload.iesy.com/s/am8B44C2WrMpxi5)| Dunfell |
| iesy RPX30 EVA-MI | V1.02 | iesy-rpx30-eva-mi-v1 | [Quick Start Guide](https://upload.iesy.com/s/fe5RndKy8ipqR4t), [Errata Sheet](https://upload.iesy.com/s/W434jHgNi2EkREQ), [User Manual](https://upload.iesy.com/s/am8B44C2WrMpxi5) | Dunfell |
| iesy RPX30 EVA-MI | V2.00 | iesy-rpx30-eva-mi-v2 | | Kirkstone |
| iesy i.MX8M Mini EVA-MI | V1.00 | iesy-imx8mm-eva-mi-v1 | [Quick Start Guide](https://upload.iesy.com/s/CzCwaX9bNWeECgj), [Errata Sheet](https://upload.iesy.com/s/LgCRokrXJL9ysqt), [User Manual](https://upload.iesy.com/s/KdLCaS9LpeQizT2) | Dunfell - Scarthgap |
| iesy i.MX93 EVA-MI | V1.00 | iesy-imx93-eva-mi | | Scarthgap |
| iesy AM62xx EVA-MI | V1.00 | iesy-am62xx-eva-mi | | Kirkstone |


### Supported functions

Below you can find a list of currently supported functions for all iesy OSM Eval Kits.

<details>
  <summary>Eval Kit functions (click to expand)</summary>

<table>
    <thead>
        <tr>
            <th>OSM Function</th>
            <th>OSM Size</th>
            <th>Application</th>
            <th colspan=3 rowspan=2>iesy RPX30 EVA-MI</th>
            <th>iesy i.MX8M Mini EVA-MI</th>
            <th>iesy i.MX93 EVA-MI</th>
            <th>iesy AM62XX EVA-MI</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td colspan=3></td>
            <td><b>V1.01</b></td>
            <td><b>V1.02<b></td>
            <td><b>V2.00<b></td>
            <td><b>V1.00<b></td>
            <td><b>V1.00<b></td>
            <td><b>V1.00<b></td>
        </tr>
        <tr>
            <td>ADC</td>
            <td>Size-0</td>
            <td>Header (2x)</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
            <td>supported</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=2>ETH A</td>
            <td rowspan=2>Size-0</td>
            <td>100M RMII</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G RGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>USB A</td>
            <td>Size-0</td>
            <td>USB 2.0 Micro</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>USB B</td>
            <td>Size-0</td>
            <td>USB 2.0 Host</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>UART A</td>
            <td>Size-0</td>
            <td>mikroBus; Header</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>UART B</td>
            <td>Size-0</td>
            <td>M.2 E-Key; Header</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>UART C</td>
            <td>Size-0</td>
            <td>Header</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>-</td>
            <td>supported</td>
            <td>
        </tr>
        <tr>
            <td>UART D</td>
            <td>Size-0</td>
            <td>Header</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>UART Console</td>
            <td>Size-0</td>
            <td>USB 2.0 Micro</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>Communication Area</td>
            <td>Size-0</td>
            <td>Antenna U.FL</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>GPIO A, B</td>
            <td>Size-0</td>
            <td>Dedicated; Header</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>SPI A</td>
            <td>Size-0</td>
            <td>Acceleration Sensor</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>SPI B</td>
            <td>Size-0</td>
            <td>mikroBus</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>SDIO A</td>
            <td>Size-0</td>
            <td>microSD</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>SDIO B</td>
            <td>Size-0</td>
            <td>M.2 E-Key</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>I2C A, B</td>
            <td>Size-0</td>
            <td>mikroBus, EEPROM, Temperature sensor</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>I2S A</td>
            <td>Size-0</td>
            <td>Audio Microphone, Speaker</td>
            <td>issue (*)</td>
            <td>issue (*)</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>I2S B</td>
            <td>Size-0</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>JTAG</td>
            <td>Size-0</td>
            <td>Debug</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td>CAN A, B</td>
            <td>Size-0</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>WIP</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>PWM [5:0]</td>
            <td>Size-0</td>
            <td>Header</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td></td>
        </tr>
        <tr>
            <td rowspan=4>ETH B</td>
            <td rowspan=4>Size-S</td>
            <td>100M MII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>100M RMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G RGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>1G SGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>USB C</td>
            <td>Size-S</td>
            <td>USB Hub to USB 3.0 Host + M.2 AKey + M.2 E-Key</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>GPIO C</td>
            <td>Size-S</td>
            <td>Header</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>RGB 18bit</td>
            <td>Size-S</td>
            <td>Header</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=2>DSI</td>
            <td rowspan=2>Size-S</td>
            <td>2 lanes to HDMI</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>4 lanes to HDMI</td>
            <td>-</td>
            <td>-</td>
            <td>issue (*)</td>
            <td>supported</td>
            <td>supported</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=2>CSI</td>
            <td rowspan=2>Size-S</td>
            <td>2 lanes to Camera</td>
            <td>on request</td>
            <td>on request</td>
            <td>on request</td>
            <td>on request</td>
            <td>WIP</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>4 lanes to Camera</td>
            <td>on request</td>
            <td>on request</td>
            <td>on request</td>
            <td>on request</td>
            <td>WIP</td>
            <td>WIP</td>
        </tr>
        <tr>
            <td>PCIe A</td>
            <td>Size-S</td>
            <td>M.2 A-Key</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=4>ETH C</td>
            <td rowspan=4>Size-M</td>
            <td>100M MII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>100M RMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G RGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G SGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>USB D</td>
            <td>Size-M</td>
            <td>USB 3.0 Host</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>GPIO D</td>
            <td>Size-M</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported</td>
        </tr>
        <tr>
            <td>SPI C</td>
            <td>Size-M</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>eDP A</td>
            <td>Size-M</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>eDP B</td>
            <td>Size-M</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>UFS</td>
            <td>Size-M</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>PCIe B</td>
            <td>Size-M</td>
            <td>M.2 M-Key</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=4>ETH D</td>
            <td rowspan=4>Size-L</td>
            <td>100M MII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>100M RMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G RGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G SGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td rowspan=4>ETH E</td>
            <td rowspan=4>Size-L</td>
            <td>100M MII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>100M RMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G RGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>1G SGMII</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>LVDS A</td>
            <td>Size-L</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported-</td>
        </tr>
        <tr>
            <td>LVDS B</td>
            <td>Size-L</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>supported-</td>
        </tr>
        <tr>
            <td>PCIe C</td>
            <td rowspan=2>Size-L</td>
            <td rowspan=2>PCIe Socket x8</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
        <tr>
            <td>PCIe D</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
            <td>-</td>
        </tr>
    </tbody>
</table>

\* see Errata Sheet 

</details>

### Hardware startup

iesy provides instructions on how to get the hardware up and running.  
There are also pre-comiled demo images allowing you to get started quickly.

* Documentation (see table above)
* [[Demo Images]]

## Working with Yocto

### iesy RPX30 EVA-MI

* [[Preparation]]
* [[Getting Started|Getting-Started-(iesy-RPX30)]]
* [[Build Image|Build-Image-(iesy-RPX30)]]
* [[Install Image|Install-Image-(iesy-RPX30)]]
* [[Build SDK]]

### iesy i.MX8M Mini EVA-MI

* [[Preparation]]
* [[Getting Started|Getting-Started-(iesy-i.MX8M)]]
* [[Build Image|Build-Image-(iesy-i.MX8M)]]
* [[Install Image|Install-Image-(iesy-i.MX8M)]]
* [[Build SDK]]

### iesy i.MX93 EVA-MI

* [[Preparation]]
* [[Getting Started|Getting-Started-(iesy-i.MX93)]]
* [[Build Image|Build-Image-(iesy-i.MX93)]]
* [[Install Image|Install-Image-(iesy-i.MX93)]]
* [[Build SDK]]

### iesy AM62XX EVA-MI
* [[Preparation]]
* [[Getting Started|Getting-Started-(iesy-AM62XX)]]
* [[Build Image|Build-Image-(iesy-AM62XX)]]
* [[Install Image|Install-Image-(iesy-AM62XX)]]
* [[Build SDK]]


## Maintainers

* Stefan Lellwitz `<lel@iesy.com>`
* Christian Biermann `<bie@iesy.com>`
* Dominik Poggel `<pog@iesy.com>`