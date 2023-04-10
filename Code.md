The code is simple in general but there are explanations shown for certain parts of each below to help understand it.

## RF_Transmitter
This is the explanation of the code for our trigger device. This code uses pin 6 as input for the motion detector and pin 5 for outputting data to the receiver. If you are using pin 2 for the power output for the transmitter make sure to uncomment the section at lines 14 and 15. It also uses pin 13 for lighting up the onboard LED.

This first part is for checking if the motion detector is outputting a 1 where it checks twice just in case of noise from the sensor. If the motion detector is outputting a 1 it will run the rest of the code in the while loop if not then nothing will happen.

![image](https://user-images.githubusercontent.com/124391869/230803943-00698ba4-875c-46de-9331-243c2315d71c.png)

This next part is the sequence we send for the receiver to read. The transmitter outputs the signal HIGH-HIGH-LOW-LOW-HIGH-LOW-HIGH-HIGH where each signal lasts for DELAY_LEN which is 50 ms. The built-in LED will turn on and off depending on the sequence being high or low. You can edit the value for ALARM_TIME if you want to increase or decrease the length of the alarm.

![image](https://user-images.githubusercontent.com/124391869/230804064-6f8e4b9a-0c95-471c-86d9-138acd5c4cde.png)



## RF_Receiver
This is the explanation of the code for our alarm device. This code uses pin 6 as input for data from the receiver, pin 3 for the buzzer, and pin 2 for the LED. It also uses pin 13 for lighting up the onboard LED.

The first part of our code which is from line 15 to line 84 reads the data from pin 6 on our receiver and sees if it's our required sequence. If the required sequence is received then it will start the next part of our code for the alarm. This will also turn the builtin LED on or off based on the received signal. 

The next part which is shown is our alarm. This code just simply turns on the LED and then sends a signal turning off and on to the buzzer for 5 seconds in order for the buzzer to make a sound.

![image](https://user-images.githubusercontent.com/124391869/230804918-47f24905-519f-41b8-9a86-6122bad2313f.png)



