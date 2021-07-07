to find your sub port use the command `ls -l /dev` find something like _TTYUSB0_

to be able to use it add `sudo usermod -a -G dialout your_user_name` so you can write to it and programming your M5stack

to push the code on specific port `pio run -t upload --upload-port /dev/ttyUSB0`    

