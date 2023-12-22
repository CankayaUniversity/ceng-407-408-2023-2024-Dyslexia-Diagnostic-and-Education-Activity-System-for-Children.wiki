# 1. Introduction
## 1.1. Purpose
This document comprehensively describes the Dyslexia Diagnosis and Educational Game System. It will explain the system’s objectives, features, user interface, what the plan is built for, and how it will be constrained to operate and respond to external stimuli. This system aims to improve children’s intelligence and help early diagnosis of dyslexia. This document aims for both the stakeholders and the developers of the system.

## 1.2. Scope of Project 
The Dyslexia Diagnostic and Educational Game System is designed for children at least four years old with dyslexia. The system will be developed to provide parents with a practical and accessible tool for early diagnosis of dyslexia in their children, making this diagnosis very easy and inexpensive. The system will help educate dyslexic children about the disease through educational games (s). Essentially, the scheme aims to reduce the financial barriers associated with diagnosing dyslexia, improving the efficiency of the diagnostic process and reducing associated costs.

## 1.3. Glossary
| TERM | DEFINITION |
|------|------------|
| WCAG | Web Content Accessibility Guidelines |
| 2FA | Two-Factor Authentication |
| IOS | iOS is a mobile operating system filed by Apple. |
| UML | UML is a standard modeling language for visually designing and understanding systems, software, and business processes. |
| Actor | Users, roles, or other systems that interact with and exist outside the system are essential components. |
| UC | They are functions or goals actors can achieve using the system. |
| Database | It is the structure where the system stores and manages its data. |
| System | It represents the software or business process boundaries where usage scenarios within applications and games occur. |
| Simon Task | It is a test of attention and reaction time. It is a test that has visible or colored stimuli in different positions and measures its accuracy. |

# 2. General Description
## 2.1. System Environment
The "Dyslexia Diagnosis and Educational Game System" is designed for children aged four and above with dyslexia. The system also considers parental profiles. Its primary goal is to provide an effective and accessible tool for early dyslexia diagnosis, making the process easy and cost-effective. Additionally, the system aids in alleviating dyslexia through educational games tailored for dyslexic children.

## 2.2. User Characteristics
The primary user base includes children aged four and above, focusing on those diagnosed with dyslexia. Additionally, parents are considered users for monitoring their children's progress within the system. An administrator with special privileges is also included to address user and system-related issues.

## 2.3. General Constraints and Assumptions
### 2.3.1. Constraints
* The system targets children aged four and above
* The games should be user-friendly and engaging for children.
### 2.3.2. Assumptions
* Users have access to a device with the necessary hardware capabilities.
* Users are familiar with basic interactive interfaces.
* Parents oversee and assist their children's interaction with the system.

# 3. Specification Requirements 
## 3.1. Interface Requirements
### 3.1.1. User Interface
The user interface of the application will be simple and user-friendly. This application will be in a web application and mobile application type. When the user enters the system, a Main page will greet him, and he must make two choices. The first choice leads to a page for preliminary diagnosis and is presented with a test consisting of games, at the end of which accuracy and knowledge are suppressed. The second selection is the Educational games section. In this part, accuracy should be increased by giving a certain number of lives in the games so that the user can improve their skills.
### 3.1.2. Hardware Interface
It is compatible with devices commonly used by children, such as tablets or computers.
### 3.1.3. Software Interface
Responsive and adaptable software for different devices. Admin interface for system management.
### 3.1.4. Communication Interface 
Online communication for user login and data storage.

## 3.2. Functional Requirements 
### 3.2.1. Diagnostic System
The system will allow users to access a diagnostic page to obtain information based on performance results in various games for a preliminary diagnosis of dyslexia. The system will provide a total average accuracy score and score-related preliminary information based on the user's performance in different games.
### 3.2.2. Diagnostic Games
The system will provide a variety of diagnostic games to evaluate different cognitive abilities. The first of these games is a letter-matching game for letters and reading skills. The second game is a Navigation game inspired by Simon Task. The third and last game is the symmetry game to measure people's visual problems. Each game will include a mechanism to measure the user's accuracy and provide feedback at the end of all games.
### 3.2.3. Educational Games
The system will offer educational games designed to develop specific skills or areas of knowledge. Educational games will include progress tracking to show the user's progress over time.
### 3.2.4. Navigation
The system will offer intuitive navigation between games and system pages. Users can quickly return to the home page from any game or diagnostic tool.
### 3.2.5. Accuracy Tracking
The system will monitor the accuracy of user responses in diagnostic and educational games. It will store accurate data to track user progress and provide analysis.
### 3.2.6. Admin Controls
Administrators can moderate content, view analytics, update game content, and handle support requests.
The system will provide an admin panel with maintenance and user support tools.
### 3.2.7. Platform Compatibility
The system will be compatible with multiple platforms, including desktop and mobile devices.
### 3.2.8. Responsive Design
The system will use a responsive design to adapt to various screen sizes and orientations. Interactive elements will be accessible and usable on all target devices.
### 3.2.9. Exit and Return
Users will be able to exit the games and return to the main menu whenever they want. The system will save the game state so users can return and continue where they left off.
### 3.2.10. Efficiency and Cost Reduction
The system will be designed to optimize resource usage to minimize operating costs. It will implement efficient data processing and storage to ensure fast loading times and reduce server costs.
### 3.2.11. User Account Management
The system will allow users to create accounts, log in, and recover forgotten passwords. Users will be able to view profile information.

## 3.3. Non-Functional Requirements
### 3.3.1. Performance
The system should provide a smooth and responsive experience by responding to user interactions within a reasonable time frame (2 seconds or less).
### 3.3.2. Scalability
The system should be designed to handle increasing users and content without significant degradation in performance.
### 3.3.3. Reliability
The system must be stable and reliable, minimize downtime (Azure's average uptime (availability time) for overall services is stated to be 99.928 percent), and ensure that users can access the platform consistently.
### 3.3.4. Usability
The user interface should be intuitive, with straightforward navigation and easy-to-understand instructions, ensuring a positive and frustration-free user experience.
* Intuitive interfaces and straightforward navigation should meet users' goal of accessing desired features in 3 clicks.
* There must be a maximum of 1 click target to access the main menu and submenus.
* During any action, the number of clicks required for users to return to the previous step should be 1.
* Important information (such as help, support, and terms of use) should be accessible in 2 clicks from the home page or any page.

### 3.3.5. Accessibility
The system must comply with accessibility standards to ensure it can be used by people with different abilities, including those with visual, auditory, or motor disabilities. Must be 99.9% compliant with WCAG 2.1 AA standards such as keyboard usage, timing adjustability, readability, and clarity.
### 3.3.6. Security
Robust security measures should be implemented to protect user data and ensure the privacy and confidentiality of sensitive information. User data is encrypted for privacy—secure login and authentication mechanisms with data encryption, 2FA.
### 3.3.7. Compatibility:
The system should be compatible with a range of devices, browsers, and operating systems, enabling users to access it from various platforms.
* Supported Browsers and Devices: For example, the two latest versions of Chrome, Safari, and Firefox, and the three latest versions for iOS(17.2.1 and above) and Android(Android 14.2.1 and above).
* Screen Resolutions: Adaptive design that can decode at least 95% of the most common screen files.
### 3.3.8. Interoperability
The system should integrate with other educational platforms, tools, or systems that schools, educators, or parents may use.
### 3.3.9. Ethical Considerations
The system should be designed and operated ethically, considering the well-being and rights of the users, particularly children.

# 4. Analysis- UML
## 4.1. Use Cases
### 4.1.1. System Use Case

<img width="313" alt="System environment" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/a16121c6-2fc0-4efb-90bc-cbe9a512bc1e">

### 4.1.2. Login Page Use Case 

<img width="386" alt="Login" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/f01ee9aa-9da0-4ad9-8986-7adae18fe81a">

| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-1        |
| Use Case Name       | Login Page  |
| Actor               | Actor, Database |
| Description         | The user logs into the application using their email and password. The user is redirected to the Forgot Password page if the password entered is incorrect. If the user is not registered, they are prompted to go to the Register page. |
| Precondition        | The user must have the application open and be on the login page. |
| Scenario            | The user opens the application and is presented with a login page. They enter their email and password. If the login attempt fails, they can reset their password. If they are a new user, to register. |
| Postcondition       | The user successfully logs into the application and is directed to the Main Page, begins the password reset process, or is directed to the registration page. |
| Exceptions          | Possible exceptions include entering an incorrect password, a failed login attempt due to a system error, or trying to log in with an email that is not registered. |
| Related Use Cases   | UC-2, UC-3  |


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-2        |
| Use Case Name       | Register    |
| Actor               | User, Database |
| Description         | The user goes through the registration process to create a new account, which includes providing personal details and setting up login credentials. |
| Precondition        | The user has launched the application and chosen to register a new account. |
| Scenario            | Upon registering, the user is prompted to enter the necessary information (name, surname, email, password). The information is submitted to the application for account creation. |
| Postcondition       | If the registration is successful, the user is taken to the Login Page. |
| Exceptions          | The registration process might only be successful if the user provides valid details, an account with the provided email already exists, or if there is an error during the registration process. |
| Related Use Cases   | UC-1         |


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-3        |
| Use Case Name       | Forgot Password |
| Actor               | User, Database |
| Description         | The user initiates a password reset process to regain access to their account. |
| Precondition        | The user must be on the Login page and have already tried to log in or selected the "Forgot Password" option directly. |
| Scenario            | The user selects "Forgot Password", inputs their email address, and follows the steps, typically including receiving a password reset link via email, creating a new password and confirming the change. |
| Postcondition       | The user has successfully reset their password and is automatically redirected to the Login page. |
| Exceptions          | Potential exceptions include the system not recognizing the email address, the user being unable to access their email account; alternatively, a system error prevents the password reset process from being completed successfully. |
| Related Use Cases   | UC-1         |

### 4.1.3. Main Page Use Case 

<img width="386" alt="Main page" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/70d56786-e482-4cf2-a26b-0335c51a6e4d">


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-4        |
| Use Case Name       | Main Page   |
| Actor               | User, System |
| Description         | The user views the application's main page to access the profile, diagnosis, and games. The user accesses the Main Page to navigate to Profile, Diagnosis, or Educational Games. |
| Precondition        | The user must be logged in to access the Main Page. |
| Scenario            | After the user logs in, the user is presented with the Main Page. User can choose to view their profile, access the diagnostic tool, or select educational games designed to help with dyslexia. The selected page is displayed. |
| Postcondition       | The user successfully navigates to one of the three options and is engaged with the selected functionality. |
| Exceptions          | Errors may occur if the user is not logged in or if a system error prevents the Main Page from displaying correctly. Additionally, an error will prompt if the user attempts to access the diagnostic tool or educational games without proper permissions. |
| Related Use Cases   | UC-5, UC-6, UC-7 |


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-5        |
| Use Case Name       | View Profile |
| Actor               | User, Database |
| Description         | The user can view their profile within the application. This typically includes personal information, diagnostic results, and other relevant data stored in the profile. |
| Precondition        | The user must be logged into the application and located on the Main Page. |
| Scenario            | The user selects "View Profile". Retrieves and displays the system's profile information. |
| Postcondition       | The user's profile information is readable and presented to him/her orderly. |
| Exceptions          | Warn when profile information cannot be accessed or there is an error retrieving profile data from the database. |
| Related Use Cases   | UC-4 |


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-6        |
| Use Case Name       | View Diagnosis |
| Actor               | User, System |
| Description         | It directs the user to the main diagnostic page within the application, making it easier to access diagnostic information. The diagnostic page can provide preliminary diagnostic results, historical data, and recommendations based on the user's specific preliminary diagnosis of dyslexia. |
| Precondition        | The user must be logged in and present on the application's Main Page. |
| Scenario            | The user selects the "Preliminary diagnosis" option on the Home Page. The system directs them to the main diagnosis page, where they can see detailed information about the dyslexia diagnosis and start testing. |
| Postcondition       | The user is redirected to the diagnostic page, where he can interact with the diagnostic information, better understand his condition, and access relevant functionalities or recommendations provided by the application. |
| Exceptions          | If there is a problem navigating the system or the diagnostic page fails to load, it will issue an error to try again. |
| Related Use Cases   | UC-4 |


| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-7        |
| Use Case Name       | View Educational Games |
| Actor               | User |
| Description         | Allows users to access the application's Educational Games from the Home Page. It is the first stage in the process of a user navigating games designed to help dyslexia. |
| Precondition        | The user must be logged in and present on the application's Main Page. |
| Scenario            | The user clicks on "View Educational Game" on the Home Page. The system directs the user to the Educational Games Home page. |
| Postcondition       | The user enters the Educational Game section and can browse, select, and interact with the available games. |
| Exceptions          | The Educational Games section cannot be accessed due to system problems or an error when loading game content. |
| Related Use Cases   | UC-4 |

### 4.1.4. Diagnosis Page Use Case 

<img width="305" alt="DiagnosisPage" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/675287c4-930c-4c61-836b-7b83559e549d">

| **Attribute**       | **Details** |
|---------------------|-------------|
| Use Case Number     | UC-8        |
| Use Case Name       | Diagnosis Page |
| Actor               | Actor |
| Description         | The user uses the main page to access the diagnosis page. The user can access the diagnosis and security information page on the diagnosis page. The user clicks "Start Diagnosis" and then plays the first Diagnosis game. After completing each game, the user's average accuracy is calculated and displayed. |
| Precondition        | The user must be logged in to access the Main Page. |
| Scenario            | The user navigates to the diagnosis page from the main page. The diagnosis page displays information about the user's diagnosis. The user navigates to the diagnosis and security information page. The diagnosis and security information page is displayed. The user starts the first game. The game is launched. The game is completed. Accuracy is calculated and displayed. |
| Postcondition       | The user receives their total average accuracy after completing all games and can navigate back to the Main Page. |
| Exceptions          | If a game is not completed or there is an error in displaying accuracy, the user may not receive the total average accuracy. |
| Related Use Cases   | Main Page, Letter Matching Game, Navigation Skills Game, Symmetry Game |



#### 4.1.4.1. Letter Matching Game Use Case

#### 4.1.4.2. Navigation Skills Game Use Case

#### 4.1.4.3. Symmetry Game Use Case

### 4.1.5. Educational Game Use Case

#### 4.1.5.1. Play Game Use Case

##### 4.1.5.1.1. Picture Matching Use Case 

### 4.1.6. Admin Use Case



