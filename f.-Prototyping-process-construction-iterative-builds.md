# The design and implementation process of physical interaction prototype is recorded --- Yuming Zeng 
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

![a5790a81bc83d882b6c737dee28a8d0](https://github.com/user-attachments/assets/7d4496e7-0f24-44ed-b26d-ff344be4d07a)


Obstacles and how to overcome them:
When trying to communicate with the computer using Arduino Uno R3, we encountered problems. According to the conventional method, the communication between Arduino Uno and the computer needs to use Python to create a serial port listening interface to realize Arduino listening. But this approach is too complicated.
I used the method of burning Arduino.
Methods reference: https://www.instructables.com/How-to-Make-a-Arduino-HID-Keyboard/

Considering that the serial listener is too complex to make, I used a keyboard simulator to implement the listener.
First of all, the prototype at this stage needs to be connected to a computer in order to demonstrate our product, which means that Arduino needs to be connected to a computer. The keyboard driver on the computer does not require any additional installation steps, which means that once the keyboard simulation input is implemented, it can be achieved to capture the motion state on any computer. This is also in line with the conceptual requirements of "Mobile".

Follow the tutorial and try to burn an Arduino into a keyboard simulator.

After writing code into Arduino normally, the DFU mode can be entered by shorting the two pins shown in the picture.

sport watch (wearable device) arduino code [the arduino code](https://github.com/woshizyw/Kirby/blob/main/the%20watch.ino)

![c36d96ce3cc25e32674d668aa1f0bd9](https://github.com/user-attachments/assets/0d7ee4db-1b95-4e05-bad5-7fc7fbd7668e)

Burn a HEX file of the keyboard to the Arduino in Flip and done.

![fe1fe701188fbe57f9f2d2d7a98e75f](https://github.com/user-attachments/assets/c5e1ab17-a4af-4566-9b97-d99bea462b79)

![image](https://github.com/user-attachments/assets/797fdaee-66dc-477d-9262-a74b3355a186)

![image](https://github.com/user-attachments/assets/e962c470-c934-42a5-8d88-f3e772e1361d)

## Physical device design and implementation Node 4

In the code, it is written that when the potential of pin 5 and pin 7 changes, the keys of keyboard A and D will be entered into the computer. In addition, I set a button to prevent the user from mis-touching. When the user presses the button and shakes the ball tilt switch, the correct signal is entered.

The next step is to fix the sensor into the model of a bracelet, here I choose to use a cardboard as the carrier of the device. After adjusting the orientation, you can paste the sensor on it.

In the code, it is written that when the potential of pin 5 and pin 7 changes, the keys of keyboard A and D will be entered into the computer. In addition, I set a button to prevent the user from mis-touching. When the user presses the button and shakes the ball tilt switch, the correct signal is entered.

The next step is to fix the sensor into the model of a bracelet, here I choose to use a cardboard as the carrier of the device. After adjusting the orientation, you can paste the sensor on it.

![image](https://github.com/user-attachments/assets/c201519a-b3e2-4127-aa01-6656792b9d47)

In addition, we also need a simple feature page to display the motion data detected by the sensor. According to the prototype diagram made by Haige and I, Yuwei needs to build the main feature function page to display the motion data. The plan will calculate the number of keystrokes entered by the simulated keyboard as the number of steps of the user's movement and display it on the page.


![image](https://github.com/user-attachments/assets/7ec2f74a-fbb8-4703-bbcb-5cd11c18ec63)



## Physical device design and implementation Node 5
In the previous stage, the detection function to detect the user's running action through the ball tilt switch has been designed. Feedback through user testing and stand up. Physical interaction needs to add more movement type detection, and two Arduino boards are used to realize the function, because the use of multiple Arduino boards is more consistent with the design concept of Social and Mobile of the course design goal.

Therefore, I designed a new user interaction action detection: high leg lift. This new interaction is also designed to meet the needs of the user and serve as our support during the demonstration phase.

Initially, we wanted to integrate the buttons in an environment, such as a high-priced board. When the user is doing a high leg lift, the number of leg lifts is recorded by touching this board. The image below is a good explanation of how this works.

![a38072456cf2856d882bc722043bbf3](https://github.com/user-attachments/assets/df12d9c2-37e0-4d91-afbd-ff131d120f45)


**However, sensors fixed in the environment, do not conform to the concept of design. In particular, it does not fit with the design philosophy of Mobile.**

So, we needed to take the design one step further and make it integrated into the user rather than fixed to the environment. I got my inspiration from some of the moves in the high leg lift: when people are doing a high leg lift, it's customary to touch the palm of the hand with the knee. If the detection button is integrated into the wearable device we designed, and the button can be touched while raising the leg, the detection can be completed.

Therefore, I transplanted the button to a small bread board, and pared the bread class on the cardboard, and kept the button down, so that users could touch the button when they raised their legs high, and then realized the detection of high lifting legs.

The picture below is the layout and setup of the upgraded physical prototype.

![1595da7ac137fd2b8be5da64a9f6957](https://github.com/user-attachments/assets/5c2bcac4-3df2-4da4-aaac-96f960a57d12)
![f38024a080fcf3c1ecf81b6d6637de4](https://github.com/user-attachments/assets/15db16e7-c21e-48ae-9b4d-53a6ab1e7afa)

In the deployment of the Arduino board, the ball tilt switch was connected between the positive terminal of the power supply and the anti-mis-touch button. One of the pins of the union button is connected to the finger Pin7. The two ends of the other button are connected to the positive electrode and GND, and the upper end is connected to Pin5. In the code, the potential changes of Pin7 and Pin5 are judged to transmit communication to the computer. Two Arduino boards are connected to the computer via USB cables. On the web page, the browser will record and display the user's movement data through the signals transmitted from the Arduino.

At this point, the design, implementation and upgrade of the physical prototype have all been completed. The physical prototype is correctly connected to the Arduino, and connected to the computer through the USB port of the Arduino board, the interaction of the functional prototype can be realized.

The construction and design process of the functional web page is as follows.

# Function page construction and function implementation---- Yuwei Zhou
## 1. Overall Design
The website is an interactive platform focused on health and fitness, offering users the ability to easily track their exercise data, engage in social interactions, and participate in challenges. The site adopts a clean user interface with a consistent color scheme (primarily soft pink tones) to enhance the visual experience. The design includes a homepage, an activity page, a profile page, and an exercise-matching page, with a bottom navigation bar integrated into each page for seamless transitions.

## 2. Page Structure and Navigation
### Homepage:
The homepage provides users with daily statistics on calories burned, exercise duration, and distance covered. It also features recent user activity, similar to a social media feed. Users can create new posts, like, and comment on other users’ posts directly from the homepage.


### Activity Page:
This page displays challenge activities and in-progress activities that users are participating in. Users can switch between viewing different activities using tabs. Each activity is displayed as a card, allowing users to join or view more details.


### Profile Page:
Users can view their exercise statistics, and achievements, follow information, and save content on this page. It also provides quick access to other personal-related information, such as updates, collections, and plans.

### Exercise Matching Page:
This page offers a feature for users to match with others for exercising together. Users can choose from various exercise types and invite friends to join.

### High Knee Record Page and Step Record Page:
These pages are designed to record real-time high knee counts and steps during a competition, allowing users to compete against an opponent and view the results.

## 3. Feature Implementation
### Page Switching and Navigation:
The website uses a bottom navigation bar for quick transitions between different pages. The icons in the navigation bar enla

