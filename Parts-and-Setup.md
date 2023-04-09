## Parts List
Here is the list of parts you will need. For the most part, you can use any RF transmitter and receiver as long as it used ASK communication. I have provided links to the motion sensor, RF transmitter, and RF receiver that I used.

* 2x Arduino Rev3
* 1x HC-SR501 PIR Motion Sensor: https://www.amazon.com/gp/product/B0897BMKR3/ref=ppx_yo_dt_b_asin_title_o01_s00?ie=UTF8&psc=1
* 1x FS1000A RF Transmitter and Receiver: https://www.amazon.com/gp/product/B01H2D2RH6/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1
* 1x Piezo buzzer
* 1x 220 Ohm Resistor
* 1x LED



## Transmitter Schematic
This is the schematic for the transmitter. One thing that is different from my actual model and code is that power for the receiver comes from port 2 while in my actual model the microcontroller I had contained two 5V output ports so I used that. If you do not have a microcontroller that contains two 5V outputs make sure to uncomment the lines I have listed in the code. You can use any I/O pins for the transmitter and motion sensor if you wanted to change the code.

![image](https://user-images.githubusercontent.com/124391869/230798037-ad4743ac-3af9-4056-a85f-50c65f902fad.png)


## Reciever Schematic
This is the schematic for the receiver. You can use any I/O pins for the receiver, LED, and piezo buzzer if you wanted to change the code. 

![image](https://user-images.githubusercontent.com/124391869/230798146-ece6a07d-5030-4a30-873c-fecd78010596.png)
