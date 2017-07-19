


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

