I used the FS1000A RF receiver and transmitter. These devices communicate with each other using RF waves of around 433 MHz. Since these devices use radio waves to communicate they are very noise sensitive so these devices usually are used in things like garage door openers. They communicate with each other using ASK or Amplitude-Shift Keying. This is where a signal gets read as 1 or 0 based on if the RF signal is high or low so simply when the transmitter receives an on signal or a 1 it outputs the normal RF wave which gets read and outputted as a 1 by the receiver and when it receives an off signal or a zero it outputs no wave so the receiver outputs nothing or a zero. The figure shown below may help in understanding this.

![image](https://user-images.githubusercontent.com/124391869/230799437-b720afa2-12c5-4c05-92bd-c796016eac9f.png)


## RF Transmitter
![image](https://user-images.githubusercontent.com/124391869/230798999-df59d096-7dd6-4c7e-9caf-3e16650c1ee5.png)

The RF Transmitter operates at 5V and can transmit data to up to 10 Kbps. This device can transmit data from around 3m to 100m based on if you solder on an antenna. Our version did not have an antenna so it operates at around 3 meters. This device has 3 pins: a 5V pin, a GND pin, and a data input pin. It also has a spot for soldering an antenna if needed.

## RF Reciever
![image](https://user-images.githubusercontent.com/124391869/230799241-43675878-85d0-488a-a02d-d7f73dba9129.png)

The RF Receiver operates at 5V. This device also has a spot where you can solder on an antenna. It also has 4 pins: a 5V pin, a GND pin, and two output data pins which both output a 1 or zero based on the received signal from the transmitter.