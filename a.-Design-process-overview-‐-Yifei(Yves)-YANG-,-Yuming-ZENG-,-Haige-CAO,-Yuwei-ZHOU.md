# 1. Poster & Promotional Material
## Poster
https://ibb.co/Jpmqn7p

(If the link didn't work, please have a look at Appendix, thanks)
## High-fidelity motion prototype
https://www.figma.com/proto/hvmhCLvnmRnQYwoOtzMzWr/3500?node-id=6-2857&node-type=canvas&t=AdcMNNytjthdxTRm-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=6%3A2857 

(Promotional materials)

# 2. Prototype Deployment Instructions
Brief: FITLINK is a hybrid software and hardware application designed specifically for university fitness beginners, aiming to overcome their dependence on gyms. By offering challenge rooms where users can initiate fitness activities anytime, anywhere, FITLINK encourages them to break free from the limitations of equipment and professional knowledge, actively engaging in partner workouts to enhance their exercise experience and motivation.

Website Simulation Application
* The codebase has been uploaded to GitHub named ‘final’.
* Clone the repository to your local machine.
* Ensure you have a compatible browser to run the HTML files locally.
* Open index.html in your browser to start using the app.

How to use the application
* Usage Homepage: Click on the '+' button to create a new post. The "Like" and "Comment" icons allow interaction with posts. 
* Activity Page: View and join fitness challenges. 
* Profile Page: View personal fitness data, updates, collections, activity plans, and achievements. 
* Exercise Mode: Select an activity type and start a session to track progress/compete. 

Hardware Demonstration(Arduino)

![image](https://github.com/user-attachments/assets/25b79888-06c7-44df-b8f9-e8fac1b48f55)

How to Use the Hardware
* Step Counter: In the step race interface, shake the bracelet to record the user's steps. Use the ‘End’ button to end the session and display the results.
* High Kick Counter: In the high kick interface, touch the button on the bracelet to record the user's high lift score. Use the ‘End’ button to end the session and display the results.

Hardware Demonstration Description

![image](https://github.com/user-attachments/assets/72fac30a-31f3-4866-8148-29a75f5d9146)

# 3. Problem Space
To define the project’s problem space, we first focused on researching the exercise behavior of university students. Studies show that many students struggle to maintain consistent workout routines due to **academic pressure, irregular schedules**, and a **lack of workout companions**. They prefer **flexible exercise options beyond gyms**, but often lack the **motivation and social interaction** needed to stay engaged. 

Research indicates that **social media platforms** and **gamified designs** show potential in promoting healthy habits, though **maintaining engagement** remains a challenge (Duro et al., 2019). Many fitness apps have adopted gamified tools, such as **idle games** that use **Pushing and Pulling Mechanisms (PPMs)** to encourage frequent participation. However, current health technologies still struggle to provide **personalized recommendations** (Agapie et al., 2018).

Guided by these insights, FITLINK aims to offer **flexible, social fitness experiences**, **personalized support**, and **gamified incentives**, while strictly adhering to **privacy protection** and **data accuracy** principles (Perez & Sokolova, 2023) to foster lasting motivation and sustainable fitness habits for users.

# 4. Design Process
## 4.1 Research: Identifying User Needs
The design process began with observations, interviews, and cultural probes to uncover challenges young people and international students face in staying active. 
Key findings showed that time management and academic stress were significant barriers to exercise. While many users preferred solo workouts, social interaction was found to boost motivation. These insights led to the development of a personalized workout recommendation system to help users manage their time effectively and stay socially engaged.
After the first stand-up meeting, the focus narrowed to university students who are fitness beginners, preferring flexible workouts beyond gyms and valuing social interaction. Four challenges were identified:
Dependence on Gym Facilities: Limited flexibility with crowded spaces and unfamiliar equipment.
Limited Workout Companions: Difficulty finding partners reduces motivation.
Boring Solo Routines: Repetitive exercises lead to boredom and inconsistency.
Lack of Motivation: Without social support, long-term fitness habits are hard to build.
## 4.2 Design: Creating FITLINK
To address these challenges, the team developed FITLINK, a social fitness app inspired by WeChat’s “Shake” function. The app offers random matchmaking in custom challenge rooms with real-time data synchronization for friendly competition. Leaderboards and progress logs gamify the experience, promoting engagement through companionship and accountability. The team used scenarios and storyboards to further refine the concept.
## 4.3 User Testing and Iterative Improvements
User testing provided key insights, leading to improvements such as:
Enhanced social challenges for group competitions.
Updated progress tracking with personalized goals and daily streaks.
These changes made the app more interactive and user-friendly, aligned with fitness beginners’ needs.
## 4.4 Front-end website Design
We first conducted a demand analysis and determined the core functions of each page, such as home page dynamics, activity display, profile statistics, sports matching functions, etc. Then we designed a framework diagram and defined the website's colour scheme, front-end style, and interactive elements to ensure visual consistency. (Refer to the high-fidelity prototype)
In the implementation phase, refer to the high-fidelity prototype interface, use semantic HTML to build the page structure, and use CSS to complete the responsive 
layout, theme colour, hover effect, and mode box style, and use JavaScript to enhance page interactivity.
After the development was completed, we conducted multiple rounds of functional and performance testing to ensure that the page was stable in implementation. Finally, we iteratively improved the page based on user feedback and optimized the navigation logic and interaction details.


## 4.5 Physical prototype Design
A physical interaction device, powered by Arduino Uno R3, was created to simulate a wearable device for collecting motion data. Sensors were mounted on cardboard that wrapped around the user’s wrist. A ball tilt switch detected arm movements, while an anti-touch button prevented accidental triggers. This device recorded movements like high-leg lifts by sensing button presses and transmitted data to the app's challenge room.
## 4.6 Evaluation
The team used User Testing and Semi-Structured Interviews for evaluation. Users found data synchronization and challenge features engaging and motivating. Positive feedback highlighted real-time sync, ease of use, and enhanced social interaction. However, users recommended improvements such as:
Clearer navigation and better data visualization.
More group interactions and achievement rewards.
Enhanced performance and personalization to boost long-term engagement.
## 4.7 Limitation
The team identified several limitations:
Technology dependence on wearables may limit accessibility.
Privacy concerns arise from sharing workout data with strangers.
Learning curve challenges for gamified features.
FITLINK integrates Social Interaction Theory to emphasize the role of connections in boosting motivation and Gamification Theory to demonstrate how rewards foster long-term engagement.
# 5. Individual contribution
Yves YANG 
Academic Paper and Secondary research /Primary research activities (Culture Probes, Interview, Observation) /Design process overview/Design requirements /Evaluation(Including interview) /Ethics analysis /Stand up feedback/ Ethics consideration.

Haige CAO
Primary design activities (Problem space, Ideation, Prototype Function, Storyboard, Scenario)/High-fidelity prototypes and motion prototypes implementation(Figma)/Make poster/Data collection(interview)/ Ethics consideration

Yuwei ZHOU
Realize the design of the web pages/ function/ data collection (observation, interview)/ Ethics consideration.

Yuming ZENG
Function design/Prototype design(Arduino)/Data collection (observation, interview)/Physical prototype implementation/Prototype presentation/Code development/ Ethics consideration


# References
Agapie, E., Chinh, B., Pina, L. R., Oviedo, D., Welsh, M. C., Hsieh, G., & Munson, S. (2018). Crowdsourcing exercise plans aligned with expert guidelines and everyday constraints. Proceedings of the 2018 CHI Conference on Human Factors in Computing Systems, 1–13.[ https://doi.org/10.1145/3173574.3173898](https://doi.org/10.1145/3173574.3173898)


Duro, L., Campos, P. F., Romão, T., & Karapanos, E. (2019). How do motivational text messages impact motivation to exercise? Implications for the design of activity trackers. Proceedings of the 13th Biannual Conference of the Italian SIGCHI Chapter: Designing the next Interaction, 1–10.[ https://doi.org/10.1145/3351995.3352043](https://doi.org/10.1145/3351995.3352043)
Leveraging idle games to incentivize intermittent and frequent practice of deep breathing | Proceedings of the CHI Conference on Human Factors in Computing Systems. (n.d.). Retrieved August 9, 2024, from https://doi.org/10.1145/3613904.3642430


Perez, C., & Sokolova, K. (2023). Is there a community of French fitness influencers on YouTube? A social network analysis approach to YouTube engagement. Proceedings of the 10th Multidisciplinary International Social Networks Conference, 13–19.[ https://doi.org/10.1145/3624875.3624878](https://doi.org/10.1145/3624875.3624878)

# Appendix

Team Design Presentation Poster
![Frame 197](https://github.com/user-attachments/assets/eb0dc8bc-928c-4a47-b1e3-c83278f539ee)
