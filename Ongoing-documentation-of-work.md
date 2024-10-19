# Design Process Overview - Yifei(Yves) YANG & Yuwei ZHOU & Haige CAO & Yuming ZENG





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



# Prototype drawing and style design ---- Haige Cao
Prototype drawing and style design

## Title 1

## Title 2


# Evaluation ---- Yves Yang



# Function page construction and function implementation---- Yuwei Zhou

## Title 1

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


# Ethics Analysis - Yifei (Yves) YANG

1. Security and Privacy of Data 

The FITLINK project requires the collection, storing, and processing of user activity data (such as steps, heart rate, calories burnt, etc.) and social interaction data (such as friend interactions and challenge records). Although these data are essential for delivering individualised experiences and social interactions, they also bring up moral dilemmas about data security and privacy.

Possible problem: Users may suffer if their private workout data is compromised or misused. This data is sensitive and may include details regarding medical issues.
In order for consumers to comprehend how and to what degree the data is being utilised, applications that share data with third-party platforms (such as social media sites) must provide them with clear information.

It is advised that FITLINK adhere to all applicable data privacy rules, including the Australian Privacy Act and the General Data Protection Regulation (GDPR).
To ensure consumers can make educated decisions, provide a clear privacy policy during user registration that outlines how data is gathered, kept, utilised, and shared.
Put robust security and encryption mechanisms in place to stop unauthorised access and data breaches.
Give people the ability to see, edit, or remove their personal data whenever they choose by providing data access and deletion tools.

2.User Consent and Transparency (UCT)


Ensuring user consent and knowledge is crucial when using FITLINK, which collects and processes user behavioural data and social interaction information.

Possible Issue: Unnecessary privacy concerns may arise if a user agrees to the usage of their data without fully understanding how the app is processing it.
It's possible that users are unaware of how applications exploit their personal information to provide social interactions and tailored suggestions.
Suggestion:
To make sure users understand how data will be used, explicitly request and acquire their consent when they register and utilise important services (such as social sharing and data syncing).
Provide clear privacy rules and terminology that describe complicated data processing procedures in plain language.
Remind users of their privacy choices on a regular basis and provide them the ability to modify their settings for data sharing and privacy.

3. Equitable and Inclusive

The primary target audience for FITLINK is foreign students, and because of the diversity and cultural backgrounds of its users, the app must be made to be fair and inclusive in order to prevent users from feeling excluded because of linguistic or cultural bias.

Potential problem: The app may make non-native users feel alienated and detract from their experience if it is not made with multilingual support or culturally sensitive features.
If cultural differences are not taken into consideration while designing the app for foreign students, some groups may not be able to fully utilise its capabilities or engage in it.

To prevent misunderstandings or culturally offensive information, it is advised that the app be supported in many languages and that translations be precise and suitable for the target culture.
To guarantee that every user has a positive experience on the platform, take into account the social and exercise patterns of other cultures while creating social interactions and fitness challenges.

4.Moral Concerns in Social Contexts

Through social elements like challenges, likes, and comments, FITLINK encourages user interaction. Nonetheless, these social characteristics could bring up a lot of moral questions, especially when it comes to social pressure, privacy, and competitiveness.

Potential Issues: When discussing progress or completing challenges, users may experience undue social pressure from close friends or social groups, which can cause stress or worry.
Users' mental health may suffer as a result of offensive remarks or improper conduct in social situations.

It is advised that users set up suitable privacy settings that let them manage who may take part in their workout challenges and what information can be shared.
To guarantee constructive and healthy interactions on social media, provide users the option to report problematic activity.
Offer a "no social mode" option so consumers can still utilise the data and fitness features without feeling obligated to socialise if they don't want to.

5.Stress and Health

Although the goal of FITLINK is to motivate users to maintain their health and increase their activity, improper design might have negative effects on both physical and mental well-being.

Potential Issues: Features that prioritise gamified incentives and social competitiveness may encourage excessive activity while ignoring health hazards or physical exhaustion.
Not achieving their fitness objectives might frustrate some people, which can raise psychological stress levels.
Exercise recommendations: To help users plan their workouts based on their individual health situations and prevent overexercising, provide exercise recommendations and health reminders.
Remind users to balance rest and exercise to prevent chronic exercise stress by sending out "rest day" reminders.
Give consumers access to resources or recommendations for mental health support so they may seek assistance when they're feeling worried or concerned.

6.Ethical Issues with Gamification Components

Through gamification features (points, medals, challenges, etc.), FITLINK encourages users to work out. These mechanisms may have a significant impact on user behaviour, particularly for users who are more competitive.

Possible Issue: Overuse of gamified incentives might cause users to prioritise "winning rewards" over the enjoyment and health advantages of exercising.
The absence of virtual rewards may cause some users to feel anxious or frustrated, which lowers their drive to work out.

It is advised that while creating gamification components, incentive systems emphasise personal development and reaching health objectives rather than overly enforcing competition.
Offer individualised gamification objectives that let users create challenges that are suitable for their level of fitness and speed while avoiding unreasonably high expectations.

Conclusion

The provision of social contact and exercise data tracking tools in the FITLINK project raises a number of ethical concerns. In order to ensure that the application helps users stay healthy while protecting their privacy, lowering social pressure, and respecting the needs of users from diverse cultural backgrounds, ethical risks can be effectively mitigated through reasonable privacy protection measures, multi-language support, health reminders, and positive social interaction design.

To guarantee that FITLINK offers users a safe, healthy, and inclusive exercise platform, the app's design should always be based on the user's well-being, emphasising data openness, user permission, and a variety of demands.





