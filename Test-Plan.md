# TEST PLAN
# 1. Introduction
## 1.1. Version Control
## 1.2. Overview

The Dyslexia Diagnosis and Educational Game System is a comprehensive tool designed to pre-diagnose dyslexia in children and provide educational activities to support their learning. The system encompasses a variety of functionalities, including user registration, login, profile management, diagnostic tests, and educational games. The system's user interface is developed in C# using the Maui template, ensuring an intuitive and accessible user experience. Key features include accuracy rate feedback from diagnostic tests, educational games to improve specific skills, and a user-friendly interface for navigating the system's offerings.

## 1.3. Scope of Project

The project scope includes testing specified use cases, test cases, and design elements outlined in the System Requirements Specification (SRS)  and Software Design Description(SDD) document. The project will focus on validating the functionality of the user interface, log-in and sign-up processes, main menu navigation, diagnostic tests, and educational games. Every feature aims to assist in identifying dyslexia in children and support their educational growth with specialized games and activities aligning with the system's objective. The testing process will ensure that all components work seamlessly and provide a reliable tool for users. Features not tested at this stage include the User Support System due to its current integration stage.

Test Design Specification outlines the methodology for testing various subfeatures, including the login button, home button, profile management, and the execution of diagnostic tests and educational games. This section ensures a structured approach to validating the system's functionality and user experience.

## 1.4. Terminology

| Acronym | Definition |
|---------|------------|
| SRS     | System Requirement Specification |
| SDD     | Software Design Description |
| UI      | User Interface |
| C       | Critical Priority: testing is blocked, and functionality is inaccessible. |
| H       | High Priority: Functional but no workaround. |
| M       | Medium Priority: Functional issues, workaround available. |
| L       | Low Priority: Minor error or message issue |

# 2. Features To Be Tested
## 2.1. User Interface (UI)

The user interface is written in C# using the Maui template. The main menu that opens after registration has three buttons: Profile, Test, and Game. Users should receive information about an accuracy rate when they enter the testing section by applying three tests. When they enter the game section, the user must play the game they want and improve themselves.

## 2.2. Login and Sign Up Screen (LSS)

The login screen features three buttons to activate application access. Users are prompted to input their email address and password to log in. Should individuals not remember their password, they may respond by pressing the "I forgot my password" button and entering their e-mail address. For registration, individuals must input their personal information by clicking the "register" button and confirming the privacy and security agreement.

## 2.3. Main Menu (MM)

The functionality of the 'Profile' button in the main menu should include displaying the user's personal information and recognizable test scores when the button is clicked. It should also be able to update the person's name, date of birth, and gender. Privacy verification should be performed when the 'Diagnostic Tests' button clicks. The 'Educational Games' button should display a list of practice games.

## 2.4. Diagnosis Tests (DT)
When the button is pressed, information about the test is presented, and confidentiality and security agreement approval is required following health regulations. Once the three consecutive tests are completed, the user is notified of a clear result and level of dyslexia.







   