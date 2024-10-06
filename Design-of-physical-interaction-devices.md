## Physical device design and implementation Node 1
Based on our design, we will design a functional physical interaction device to be used as an exhibit demonstration for Tradeshow.
In our design, we expect to obtain the user's motion status through wearable devices, and to be able to display and obtain motion data.
![5a8a62a932e91875d77c2debf209d18](https://github.com/user-attachments/assets/6c2f971c-0da3-4f99-a08e-b7798501ccfb)

## Physical device design and implementation Node 2
The current design goal is to display each other before the user through the recording of the wearable device as a method for the user to motivate each other before.

Breaking down the requirements leads to three tasks of functional prototyping:
1. An exercise bracelet detects movement.
2. Motion state is converted to data.
3. The data is displayed in the APP (computer) which means the computer can receive the signal.

Under the analysis of these requirements, the design can use Arduino as the medium of communication before the hardware. In the sensors provided by Arduino, the ball tilt switch can be used as the detection of the motion state.

Using a ball tilt switch has the following advantages and disadvantages.
Advantages: Simple, quick and convenient to use, no extra steps are required, only need to connect to the circuit, and record the state when the circuit is closed.
Cons: The ball tilt switch may remain on or off continuously due to gravity. A device is required to control the enabling of this sensor.

## Physical device design and implementation Node 3
Through the ball tilt switch, the motion state is obtained.
![af35f8fae9a8873736cf8a1a154f84b](https://github.com/user-attachments/assets/53638a90-0712-49b7-b603-b2e78d044000)

Obstacles and how to overcome them:
When trying to communicate with the computer using Arduino Uno R3, we encountered problems. According to the conventional method, the communication between Arduino Uno and the computer needs to use Python to create a serial port listening interface to realize Arduino listening. But this approach is too complicated.
I used the method of burning Arduino.
Methods reference: https://www.instructables.com/How-to-Make-a-Arduino-HID-Keyboard/

Considering that the serial listener is too complex to make, I used a keyboard simulator to implement the listener.
First of all, the prototype at this stage needs to be connected to a computer in order to demonstrate our product, which means that Arduino needs to be connected to a computer. The keyboard driver on the computer does not require any additional installation steps, which means that once the keyboard simulation input is implemented, it can be achieved to capture the motion state on any computer. This is also in line with the conceptual requirements of "Mobile".

Follow the tutorial and try to burn an Arduino into a keyboard simulator.

After writing code into Arduino normally, the DFU mode can be entered by shorting the two pins shown in the picture.

![bb85e4577cfac5df6f08b3c5a7bc042](https://github.com/user-attachments/assets/15813658-c664-4682-aec1-c53c09bd962a)

Burn a HEX file of the keyboard to the Arduino in Flip and done.

![image](https://github.com/user-attachments/assets/159e3422-afb2-4613-b65a-8b56eeb97a3b)

![image](https://github.com/user-attachments/assets/e962c470-c934-42a5-8d88-f3e772e1361d)




