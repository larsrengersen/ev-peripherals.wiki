Welcome to the ev-peripherals wiki!

# Current version/status
The implementation currently includes taking inputs from three temperature sensors and using y= ax+b formulas translate that into PWM signals to control three Pierburg CWA pumps. The temperature measured and the duty cycle (%) are shown on a LCD.
First working version shown in blogpost https://www.oudevolvo.nl/english/2017/02/22/controlling-pierburg-cwa50-pump-using-arduino-successfull/

# Ideas / To Do
* Optimise code to make it more generic / object oriented
* Add flow control
* Link to external watchdog
* Integrate Blynk voor GPRS connection and control
* Add relay board to switch devices on/off
* Add Fona 808 GPS input
* Read certain CAN messages
* Output parameters to CAN messages instead of LCD
* Add voltmeter
