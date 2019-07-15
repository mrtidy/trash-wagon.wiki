We're starting with a [https://www.raspberrypi.org/products/raspberry-pi-3-model-a-plus/](Raspberry Pi 3 Model A+).  The project with use a Raspberry Pi because we have them around and are familiar with them.  Choosing a 3 A+ was just because that was the first one found.  We may choose a different model and we add more features.

## Preparation
Before we even turn the RPi on we have to do some preparation.  The [CAN HAT](https://www.waveshare.com/wiki/RS485_CAN_HAT) was added in hopes of getting a native CAN device in Linux.  Yellow and green wire was added with green for L and yellow for H.  Anderson Powerpole connectors were added with the same coloring as the wires so that the motor controllers and whatever else we end up with on the CAN bus.

![RPi Preparation](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/RaspberryPi-preparation.jpg)

Unfortunately, to really test out the ability for our code on the Raspberry Pi to talk to the motor controller over CAN we had to set up quite a lot.  Here is the most basic setup we could create.

![RPi basic setup](https://github.com/mrtidy/trash-wagon/blob/master/wiki-content/RPi-basic-setup.jpg)