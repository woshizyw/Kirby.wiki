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

## Physical device design and implementation Node 4

In the code, it is written that when the potential of pin 5 and pin 7 changes, the keys of keyboard A and D will be entered into the computer. In addition, I set a button to prevent the user from mis-touching. When the user presses the button and shakes the ball tilt switch, the correct signal is entered.

The next step is to fix the sensor into the model of a bracelet, here I choose to use a cardboard as the carrier of the device. After adjusting the orientation, you can paste the sensor on it.

In the code, it is written that when the potential of pin 5 and pin 7 changes, the keys of keyboard A and D will be entered into the computer. In addition, I set a button to prevent the user from mis-touching. When the user presses the button and shakes the ball tilt switch, the correct signal is entered.

The next step is to fix the sensor into the model of a bracelet, here I choose to use a cardboard as the carrier of the device. After adjusting the orientation, you can paste the sensor on it.

![74f2ad51afb56ff3bc9fe446216596a](https://github.com/user-attachments/assets/3f43ec08-b393-4ea3-9930-fd1ecf8b6eb6)

In addition, we also need a simple feature page to display the motion data detected by the sensor. According to the prototype diagram made by Haige and I, Yuwei needs to build the main feature function page to display the motion data. The plan will calculate the number of keystrokes entered by the simulated keyboard as the number of steps of the user's movement and display it on the page.
![image](https://github.com/user-attachments/assets/7ec2f74a-fbb8-4703-bbcb-5cd11c18ec63)

`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>counter</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #F4D5D5;
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }
        .container {
            max-width: 375px;
            margin: 0 auto;
            background-color: white;
            border-radius: 10px;
            padding: 20px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            text-align: center;
        }
        h1 {
            font-size: 24px;
            color: #333;
        }
        .steps {
            font-size: 24px;
            margin: 20px 0;
            color: #E46F63;
        }
        .step-count {
            font-size: 48px;
            color: #333;
        }
        .buttons {
            display: flex;
            justify-content: center;
            margin-top: 20px;
        }
        .buttons button {
            background-color: #E46F63;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }
        .buttons button:hover {
            background-color: #D05453;
        }
        .footer-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: #E46F63;
            padding: 10px 0;
            display: flex;
            justify-content: space-around;
        }
        .footer-nav img {
            width: 25px;
            height: 25px;
        }
        .footer-nav img {
             width: 25px;
             height: 25px;
             transition: transform 0.3s ease, filter 0.3s ease;
        }
        .footer-nav img:hover {
            transform: scale(1.2);
            filter: brightness(1.3);
        }
    </style>
</head>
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
</html>
`

