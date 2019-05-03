# Design Documentation
![Imgur](https://i.imgur.com/yTDPUf9.jpg)
![IMU + PI](https://imgur.com/WGIHlH8)
## Components
1. Pants
2. Adafruit IMU
3. Raspberry Pi
4. Android Phone

## Interaction
* Adafruit IMU -> Raspberry Pi
Adafruit is responsible for the collection of data, which is then reported to the Raspberry Pi.
The Pi runs a script called server.py that calls the bn0.py file to initiate data collection.

* Pi -> Phone Application
Once the user presses the start button on the phone application, a signal is sent to the bluetooth server along with a timestamp. Once this is received the pi initiates data collection, until the stop signal is received upon the second press of the user on the phone application.

* Squat Classification
The classification occurs on-board the raspberry pi for the single pi implementation, in the future, classification is planned to occur on the android application.

Once the squat is classified, the pi returns the result to the phone application which is listening continuously for a response from the server.



![APPLICATION](https://imgur.com/yTDPUf9)