If you want to add some flashy RGB LEDs to your smart alarm project, this is the place to be! The APA102C ([datasheet](https://cdn-shop.adafruit.com/product-files/2343/APA102C.pdf)) perfectly fit our project. Since the PWM (pulse-width-modulation) output of the Raspberry Pi Zero is already used for generating audio output we are not able to use similar LEDs like the WS2812B ([datasheet](https://cdn-shop.adafruit.com/datasheets/WS2812B.pdf)) aka Neopixles because they need to be controlled by real hardware PWM pins. The APA102C LEDs in contrast come with an in-built continuous oscillation PWM which can simply be controlled by SPI (Serial Peripheral Interface). See [this adafruit tutorial](https://learn.adafruit.com/adafruit-dotstar-leds/overview) about the differences between Dotstar and Neopixles.

## 1. Preparation
...

## 2. Soldering LEDs
...

## 3. Assembly
...








***

**NOTE:** This is still in experimental phase and not yet published

To add colorful RGB LEDs, you gotta:

Using APA102C since they don't need RPI zeros PWM (which is covered by the audio generation). APA102C has an inbuild pwm driver chip inside the LEDs already and speaks SPI.

Example:
http://www.ebay.de/itm/361662919560

### 1. activate spi
* sudo raspi-config
* Interfacing options
* SPI -> activate
* sudo reboot

### 2. Wiring
* Using a 3A power supply for RPI 2 seems to be strong enough powering 1m with 30 LEDs
* GND to pin 25: Ground
* CI to pin 23: GPIO11 (SPI_CLK)
* DI to pin 19: GPIO10 (SPI_MOSI)
* 5V to pin 04: power

### 3. Software
* clone tinues APA102_Pi library: https://github.com/tinue/APA102_Pi (in home folder!)
* cd
* git clone https://github.com/tinue/APA102_Pi.git


### 4. Assemble for Smart Alarm

