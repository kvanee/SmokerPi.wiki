# SmokerPi

A Nodejs web application intended to be run on a raspberry pi (I'm using the zero W) used to control the temperature of a BBQ smoker by toggling a blower. 

Current version with PCB hat and 3D printed case
![hardware_image_1](https://i.ibb.co/jLL805p/20230326-192521.jpg)

Prototype
![hardware_image_1](https://preview.ibb.co/fOBqrx/20180429_170052.jpg)
![hardware_image_1](https://preview.ibb.co/kekfPH/20180429_170134.jpg)

## Getting Started

TODO: These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

Raspberry Pi with Raspbian 

Nodejs - Use [this](https://github.com/sdesalas/node-pi-zero) to update nodejs on the Pi Zero W.

* Smoker thermometer: https://www.adafruit.com/product/3290
* Meat thermometer: https://www.auberins.com/index.php?main_page=product_info&cPath=20_15&products_id=285
* 2xThermometer Amplifier: https://www.adafruit.com/product/3328
* 5v relay to control the fan/blower: https://smile.amazon.com/gp/product/B00VRUAHLE/ref=oh_aui_search_detailpage?ie=UTF8&psc=1

### Installing

To test things out locally pass 'true' into the debug parameter of bbqMonitor: https://github.com/kvanee/SmokerPi/blob/master/app.js#L28 

## Deployment

On the raspberry pi run

```
sudo node app.js
```

## Built With

* [RaspberryPi](https://www.raspberrypi.org/) - Hardware
* [NodeJS](https://nodejs.org/en/) - JS Runtime
* [Express](https://expressjs.com/) - Web Framework
* [Socket.io](https://socket.io/) - 'Real time engine'

## Authors

* **Kelly Vanee** - *Initial work* 

See also the list of [contributors](https://github.com/kvanee/SmokerPi/graphs/contributors) who participated in this project.

## License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details

## PCB Design
[[https://github.com/kvanee/SmokerPi/blob/master/PCB_SmokerPiHatPCB_20190525190314.png|alt=PCBTop]]

https://easyeda.com/kelly.vanee/smokerpihat

