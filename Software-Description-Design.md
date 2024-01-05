# 1. Introduction
## 1.1 Purpose
This Software Design Document is intended for the project “Dyslexia Diagnosis Tests and Educational Games,” an inclusive digital solution aimed at diagnosing and supporting children with dyslexia at four or older years old. The primary goal of this document is to provide a detailed plan for the design and development of the software. It will serve as a guide for the development and a reference for stakeholders to clearly understand the project's design development and implementation strategies.

Dyslexia, a widespread disease affecting reading, writing, and spelling, is often misunderstood and underdiagnosed. Dyslexia is complex; it varies significantly in its presentation, making it difficult to identify with only observation. It changes differently from person to person, influenced by various factors, including language, age, and education. Due to those facts, there is a widespread lack of understanding and numerous misleading conclusions about dyslexia. Many still see it as just a reading disorder, ignoring its impacts on learning and cognition.

In addition, professional diagnosis of dyslexia can be costly. It often contains comprehensive assessments by psychologists, educators, or speech-language therapists. In many regions, especially low-income areas, access to tools capable of diagnosing dyslexia is limited. Parents must travel long distances, adding to the overall cost and difficulty of obtaining a diagnosis.

Schools may lack the resources or trained personnel to identify and support students with dyslexia effectively. Without a proper diagnosis, students with dyslexia often are unsuccessful in their academic lives, and that leads to long-term educational and social consequences.

The aim of our Dyslexia Diagnosis Tests and Educational Games is to facilitate all these problems by giving children two types of games, one for diagnosing dyslexia and the second for increasing their skill development. Diagnosis involves engaging in three innovative and child-friendly tests: Letter Matching, Navigation Skills, and Symmetry. Those tests will test children’s cognitive and linguistic abilities related to reading, writing, and directional knowledge. For skill improvement, a Picture Matching Game will be available. This game is designed to address specific challenges faced by children with dyslexia. After children play the diagnosis game, depending on their score, accuracy will be calculated and shown on the screen. The accuracy will tell parents whether their children are at risk of having dyslexia disease. 

This document outlines the software’s overall structure, including the high-level architecture, data flow, user interface design, and algorithm for diagnosis and educational activities. It also addresses critical factors such as security, privacy, and compliance with relevant academic and health standards.

This implementation of “Dyslexia Diagnosis Tests and Educational Games” will provide a significant advancement in educational technology, offering an efficient tool for early dyslexia detection and intervention.

## 1.2 Scope of Project
This document contains a complete description of the design of “Dyslexia Diagnosis Tests and Educational Games.” While using the application, the user is expected to log in.  After login, a child-friendly screen with two options will be provided—one for dyslexia diagnosis tests and one for educational games. Letter Matching Test is a test that tests the children’s reading abilities. The test will show four random letters and an answer letter, and the children will choose the correct letter among the four random letters. Navigation Skills Test is a test that tests the children’s directional knowledge. The test will display alerts based on location and left/right buttons for selection. The children will try to go to that location using the left/right buttons. The Symmetry Test is a test that tests the children’s visual abilities. The test will display four random pictures and one answer, and the children will choose the correct symmetrical match.

## 1.3 Overview of the software architecture
access to the application on both mobile and desktop using ReactJS, HTML, and CSS. The business logic will access the data through RESTful APIs provided by .NET Core. OAuth and JWT will be used for user login and authorization, ensuring the application's security. All these components will be hosted on the Azure cloud service, enabling the application to run and scale online. 
![WhatsApp Görsel 2024-01-04 saat 19 58 59_e628a140](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/8aa16190-5447-4141-b5fd-2834e2015b75)
# 2. Requirements
## 2.1 Functional Requirements
### 2.1.1. User Registration and Login System
* A system that allows users to register and log in to the application.
* Secure storage of user information.
* A user interface suitable for children's ages.
### 2.1.2. Dyslexia Diagnosis Module
* Interactive tests and assessments to determine users' dyslexia status.
* Record test results and provide feedback to parents/users.
### 2.1.3. Educational Games Module
* A variety of educational games that address challenges specific to dyslexia.
* Each game has goals to improve children's reading and writing skills.
* We are monitoring children's progress through games and recording this progress.
### 2.1.4. Parent/User Monitoring and Reporting
* Parents can monitor the child's activities and progress within the application.
* We are providing periodic reports and recommendations to parents.
### 2.1.5. User-Friendly Interface
* An intuitive and visually appealing user interface that children can easily use.
* Easy navigation and straightforward instructions within the app.
### 2.1.6. Data Security and Privacy
* Secure storage and processing of user data.
* Clearly state privacy policies and protect users' data.
### 2.1.7. In-App Help and Support
* Help sections that guide users on how to use the app.
* Availability of technical support and feedback mechanisms.
## 2.2. Non-Functional Requirements
### 2.2.1. Performance
* Fast loading of the app and low latency.
* Performance optimized for multi-user support.
* Scalability and resource management are provided by Azure infrastructure.
### 2.2.2. Security
* Encryption of user data and secure data transfer.
* Effective use of Azure security features (e.g., firewalls, authentication mechanisms).
* Privacy policies and compliance are designed specifically for children.
### 2.2.3. Availability
* It is an easy-to-understand and intuitive user interface.
* The design is suitable for children's age and skill levels.
* Multi-platform support (e.g., iOS, Android, web).
### 2.2.4. Reliability
* High availability and reduced system interruptions.
* Managing data backup and disaster recovery plans via Azure.
* Automatic updates and regular maintenance.
### 2.2.5. Scalability
* It automatically increases resources as users increase.
* We are leveraging Azure's scaling capabilities.
* Flexible management of data storage and processing capacities.
### 2.2.6. Compatibility
* Compliance with local and international laws regarding protecting children's data.
* Compliance with educational standards and best practices for dyslexia.
### 2.2.7. Sustainability
* Use of Azure's environmentally friendly features for energy-efficient operations.
* Long-term sustainable development plans.
## 2.3. Constraints and Assumptions
The system will be optimized for desktop and mobile devices. Performance will decrease due to internet connection requirements and low internet speeds. There will be compliance with legal regulations regarding children's data privacy and security. There will be compliance with regulations regarding education and health.
* The system assumes a reliable internet connection.
* It operates within the constraints of web browser capabilities.
# 3. Architecture
## 3.1. A High-Level Overview of the Software Architecture
Consists of three tiers: client, server, and database. The arch project is architecture-based on a cross-platform application running on .NET Core and has a user interface developed using ReactJS, HTML, and CSS. This application will store critical data using the MySQL database, and the business logic will access this data through RESTful APIs provided by .NET Core. OAuth and JWT will be used for user login and authorization, ensuring the security of the SECU application. These components will be hosted on the Azure cloud service, enabling the application to run and scale online.
![presentation](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/f336842e-41f0-4e72-bc30-f171ab11a0a9)
## 3.2. Used Technologies
* Back-End Programming: .NET Core for application server, MySQL for Database
* Front-End Programming: ReactJS, HTML, and CSS.
# 4. Diagrams or Sketches of the Architecture
## 4.1. Class Diagram
![DyslexiaClassDiagram drawio](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/126468592/e6d14519-c9ec-4339-886d-4fd52a19c01f)
## 4.2. Activity Diagram
### 4.2.1 System Activity Diagram
![SystemAcitivity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/aa050966-2ccf-4296-9078-5117ce4333ce)
### 4.2.2 Login Activity Diagram
![Login_acitivity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/0b1685f7-b879-4c2e-86d8-45a24564458d)
### 4.2.3. Register Activity Diagram
![register_activity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/19ffa8f8-7576-4a9f-845c-1c947b60ae16)
### 4.2.4. Profile Activity Diagram
![profile_activity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/3530a8e2-704e-42df-9684-67c7b524d251)
### 4.2.5. Diagnostic Tests Information Activity Diagram
![diagnostic_info](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/85e3137e-794a-49f6-8c41-b9086d4f0257)
### 4.2.6. Letter Matching Test Activity Diagram
![letter_matching](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/1751930b-cbf0-4519-906c-fd66f2b604fe)
### 4.2.7. Navigation Skills Test Activity Diagram
![navigation_acitivity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/83a53597-1f4b-4833-915d-df295eb8c6e5)
### 4.2.8. Symmetry Test Activity Diagram
![symmetry_activity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/3467b856-efd1-41f3-9137-364c7e92d1ab)
### 4.2.9. Educational Game Activity Diagram
![education_game_activity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/5ab23aea-5653-4412-9429-ca0fa87fc2aa)
### 4.2.10. Picture Matching Game Activity Diagram
![picture_activity](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/109674380/6b4f8d46-0c45-4d4f-b653-0e285ef6e5fb)
## 4.3. Sequence Diagram
### 4.3.1. Login Sequence Diagram
![login_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/053ce208-1424-4ae9-a7f7-ece3b6ca707f)
### 4.3.2. Register Sequence Diagram
![register_seqeunce](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/bf1c085c-f1ef-4c1b-96e2-0399c892256f)
### 4.3.3. Profile Sequence Diagram
![profile_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/3c46e87e-5bf0-4f35-8baf-99abe4914d5f)
### 4.3.4 Diagnostic Tests Information Sequence Diagram
![diagnostic_test_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/ac0bc627-fa47-4f66-81fd-295f980a3d1b)
### 4.3.5 Letter Matching Test Sequence Diagram
![letter_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/751efd59-03c9-4582-9b0d-e63250156d7f)
### 4.3.6 Navigation Skills Test Sequence Diagram
![navigation_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/00a1bae2-6fbb-4e46-b31d-616fa453798b)
### 4.3.7 Symmetry Test Sequence Diagram
![symmetry_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/b5b212c9-0b98-4a99-a667-469581eb222e)
### 4.3.8 Educational Game Sequence Diagram
![education_game_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/9b259c70-6e2a-4e63-8c99-ae3396ac8890)
### 4.3.9 Picture Matching Game Sequence Diagram
![picture_sequence](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/79020812/3e1caf83-c6bd-431b-8811-f5eb783586bf)
# 5. User Interface Detailed Design
## 5.1. Detailed design of each component
### 5.1.1. Login Page
![LoginPage](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/b5f6c585-3e94-4e71-b0d4-a169e1c452f1)
### 5.1.2. Registration Page
![Registration Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/ed7cf84c-769f-47fa-a2c6-08463fb84dba)
### 5.1.3. Privacy Agreement for Registration
![Privacy Agreement for Registration](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/001904a4-3b71-4963-9b7a-c4d8c31ec5db)
### 5.1.4. Forgot Password Page
![Forgot Password Page1](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/b3a90342-4e39-42d6-aa2e-891fd2c0a364)

![Forgot Password Page2](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/a25ac5f7-a09e-4374-b70d-6e2058ac44f3)
### 5.1.5. Main page
![Main Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/e127a0f4-cdfd-4ea9-96de-d3affaba6c0c)
### 5.1.6. Privacy Agreement for Diagnostic Tests Page
![Privacy Agreement for Diagnostic Tests Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/360338df-4dac-4785-9d39-e70e52f3061f)
### 5.1.7. Letter Matching Test Information Page
![Letter Matching Test Information Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/6d6c4a95-0a32-4fd4-8d8f-e8caf9fec3dc)
### 5.1.8. Letter Matching Test Page
![Letter Matching Test Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/3b9b0528-1c2a-40d3-a581-f2fddabfe26d)
### 5.1.9. Navigation Skill Test Information Page
![Navigation Skill Test Information Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/9948ee8e-f3a7-4c64-97c5-98b75797aaf0)
### 5.1.10. Navigation Skill Test Page
![Navigation Skill Test Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/e647b81d-95ef-4daf-b681-6c6027af5419)
### 5.1.11. Symmetry Test Information Page
![Symmetry Test Information Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/2f782f55-6ccc-4205-9702-3045585c86f4)
### 5.1.12. Symmetry Test Page
![Symmetry Test Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/2336091b-a6a2-4fc7-9030-50eb6472c6d3)
### 5.1.13. Educational Game Page
![Educational Game Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/2417276c-790d-4a46-bfab-0074aa2c334f)
### 5.1.14 Picture Matching Game Information Page
![SON](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/1ac1126e-a64f-4238-88c5-20e1ddb3318a)
### 5.1.15 Picture Matching Game Page
![Picture Matching Game Page](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Dyslexia-Diagnostic-and-Education-Activity-System-for-Children/assets/116112022/7d039cf2-a8f9-433b-9750-957b2b056b3d)
# 6. Implementation
## 6.1. Technologies Used
* Frontend: Angular, HTML5, CSS3, JavaScript
* Backend: ASP.NET Core, Node.js
* Database: My SQL
# 7. Testing
## 7.1. Testing Strategies
* Unit testing for individual components.
* Integration testing for end-to-end system functionality.
* User acceptance tests.
# 8. Conclusion 
The Software Design Description (SDD) document is for the “Dyslexia Diagnostic Tests and Educational Games” project for dyslexic children aged four years and above. It outlines a comprehensive software development plan focused on early detection and support for children with dyslexia. The software has a user-friendly interface designed for children and includes diagnostic tests and skill-building activities. .NET Core uses a robust architecture that combines ReactJS, HTML, CSS, and MySQL with security and privacy considerations. Hosted in Azure, it provides scalability and performance. The document covers functional and non-functional requirements, user interface design, and implementation details, emphasizing accessibility, ease of use, and compliance with education and healthcare standards.



