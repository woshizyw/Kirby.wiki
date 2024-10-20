# Design Process Overview - Yifei(Yves) YANG & Yuwei ZHOU & Haige CAO & Yuming ZENG

Done （The details are in the corresponding document）

# The design and implementation process of physical interaction prototype --- Yuming Zeng 
## Design ideas
Users need to use wearable devices to record motion data in real time. When the user matches and exercises with strangers in the app, the wearable device needs to receive motion signals and display these signals on the screen, so as to carry out a small race between users.

## Physical device Functional splitting
The design task is the need to use user movement data of each other as a competition through the recording of wearable devices, as a method for users to motivate each other to move together and accompany the movement.

1. An exercise bracelet detects movement.
2. Motion state is converted to data.
3. The data is displayed in the APP (computer) which means the computer can receive the signal.

Under the analysis of these requirements, the design can use Arduino as the medium of communication before the hardware. In the sensors provided by Arduino, the ball tilt switch can be used as the detection of the motion state.

The use of Arduino can be used as a communication tool for the hardware.

A ball tilt switch can be used as a detection of the motion state.

## To achieve communication with the computer
Through the ball tilt switch, the motion state is obtained.

![1b766823c5a74c848bfdc83c6801aa6](https://github.com/user-attachments/assets/7d7782c2-d372-44ea-9e38-eab0efda77bd)


I will use the method of burning Arduino for the communication between hardware. I refer to the tutorial below to provide ideas for my implementation.
Methods reference: https://www.instructables.com/How-to-Make-a-Arduino-HID-Keyboard/

Considering that the serial listener is too complex to make, I used a keyboard simulator to implement the listener.
First of all, the prototype at this stage needs to be connected to a computer in order to demonstrate our product, which means that Arduino needs to be connected to a computer. The keyboard driver on the computer does not require any additional installation steps, which means that once the keyboard simulation input is implemented, it can be achieved to capture the motion state on any computer. This is also in line with the conceptual requirements of "Mobile".

Follow the tutorial and try to burn an Arduino into a keyboard simulator.

After writing code into Arduino normally, the DFU mode can be entered by shorting the two pins shown in the picture.

sport watch (wearable device) arduino code [the arduino code](https://github.com/woshizyw/Kirby/blob/main/the%20watch.ino)

![bb85e4577cfac5df6f08b3c5a7bc042](https://github.com/user-attachments/assets/15813658-c664-4682-aec1-c53c09bd962a)

Burn a HEX file of the keyboard to the Arduino in Flip and done.

![image](https://github.com/user-attachments/assets/159e3422-afb2-4613-b65a-8b56eeb97a3b)

![image](https://github.com/user-attachments/assets/e962c470-c934-42a5-8d88-f3e772e1361d)

## Completion of running action detection

Code development:

The input of the A and D keys is transmitted to the computer by monitoring the electric potential change of pin 5 and pin 7.
A button is designed to avoid the false trigger of the user and ensure the accuracy of the signal input.
The input signal is received by the computer only when the user presses the button and shakes the ball tilt switch.
Fixed hardware:

Cardboard was selected as the carrier of the bracelet device, and the sensor was fixed on the cardboard.
After adjusting the orientation of the sensor, it was pasted onto the cardboard to complete the preliminary construction of the bracelet model

![74f2ad51afb56ff3bc9fe446216596a](https://github.com/user-attachments/assets/3f43ec08-b393-4ea3-9930-fd1ecf8b6eb6)

It is planned to present the motion data detected by the sensor on the page, and the number of keystrokes from the simulated keyboard input is calculated as the number of steps of the user and displayed on the feature function page. Yuwei will be responsible for building the core functionality of this page. This will enable the user to visually view the movement data and track the user's movement and exercise data.


![image](https://github.com/user-attachments/assets/7ec2f74a-fbb8-4703-bbcb-5cd11c18ec63)



# Haige Cao

## ldeation (eg. brainstorming notes)

Done （The details are in the corresponding document）

## Scenario development

Done （The details are in the corresponding document）

## Interaction storyboards
Done （The details are in the corresponding document）

## High-fidelity models
![1729406247035](https://github.com/user-attachments/assets/36e845e8-01bd-4c5e-b5ac-666c3c3879f6)


#  Yifei (Yves) Yang

## Academic Paper and Secondary research

Done （The details are in the corresponding document）

## Primary research activities

Done （The details are in the corresponding document）

## Design requirements

Done （The details are in the corresponding document）

## Evaluation

Done （The details are in the corresponding document）

## Ethics analysis / Consideration

Done （The details are in the corresponding document）

## Stand up feedback

Done （The details are in the corresponding document）


# Function page construction and function implementation---- Yuwei Zhou


## The Function Page Code

<body>

    <div class="container">
        <h1>STEP RECORD</h1>
        <div class="steps">
            <p>User1:<span class="step-count" id="aStepCount">0</span></p>
            <p>User2:<span class="step-count" id="dStepCount">0</span></p>
        </div>
        <div class="buttons">
            <button id="resetBtn">Reset</button>
        </div>
    </div>

    <div class="footer-nav">
        <img src="images/Frame 30.png" alt="Home Icon">
        <img src="images/Frame 31.png" alt="Calendar Icon">
        <img src="images/Frame 32.png" alt="Workout Icon">
        <img src="images/Frame 33.png" alt="Profile Icon">
    </div>

    <script>
        let aPressCount = 0;  // A press times
        let dPressCount = 0;  // D press times
        let aStepCount = 0;   // A steps
        let dStepCount = 0;   // D steps

        const aStepDisplay = document.getElementById('aStepCount');
        const dStepDisplay = document.getElementById('dStepCount');
        const resetBtn = document.getElementById('resetBtn');

        // update
        function updateSteps() {
            aStepDisplay.textContent = aStepCount;
            dStepDisplay.textContent = dStepCount;
        }

        // Listen press event
        document.addEventListener('keydown', (event) => {
            if (event.key === 'a' || event.key === 'A') {
                aPressCount++;
                if (aPressCount >= 10) {
                    aStepCount++;
                    aPressCount = 0; // reset 
                }
            }
            if (event.key === 'd' || event.key === 'D') {
                dPressCount++;
                if (dPressCount >= 10) {
                    dStepCount++;
                    dPressCount = 0; // reset
                }
            }
            updateSteps();
        });

        // reset steps
        function resetSteps() {
            aPressCount = 0;
            dPressCount = 0;
            aStepCount = 0;
            dStepCount = 0;
            updateSteps();
        }

        // reset evnet 
        resetBtn.addEventListener('click', resetSteps);

        // initalize 
        updateSteps();
    </script>
</body>






