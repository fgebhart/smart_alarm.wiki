To add colorful RGB LEDs, you gotta:

### 1. install pigpio like this:
* wget https://github.com/joan2937/pigpio/archive/master.zip
* unzip master.zip
* cd pigpio-master
* make -j4
* sudo make install

### 2. Connect wires the right (new) way:
* LED Power = 5V pin#04
* LED Ground = pin#34
* LED Data = GPIO13 pin#33 (therefore remove "PWM Audio left" since we are just using "PWM Audio right"

### 3. Make sure pigpio deamon is started on bootup by adding the following line to the autostart.sh script:
* sudo pigpiod
(note: will be updated on repository files)

### 4. Add the following line to the end of /boot/config.txt
* force_pwm_open=0
* this disables the de-popping, which means analogue audio is stopped and started each time


