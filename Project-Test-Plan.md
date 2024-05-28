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

### 2.4.1. Letter Matching Game (LMG)

The letter image and four option buttons should appear when the game opens. One of the options must be selected. The user must click on the next button to move on to the next stage of the game.

### 2.4.2. Navigation Game (NG)

When the game opens, two direction names should appear, and two options should be available. The user must choose one of the two options and click the following button to move on to the next stage.

### 2.4.3. Symmetry Game (SG)

When the game opens, a half picture should appear below it, and the symmetry of the given picture should appear in the options. One of the options that occurs needs to be selected. If the user has made a selection, he/she should be able to proceed to the next testing stage with the button below.

### 2.4.5. Accuracy Rate Page (ARP)

When the tests are completed, the user should be able to see the accuracy percentage on this page. Information should be given depending on this accuracy rate. The user should be able to return to the main page by pressing the Return Main Page button.

## 2.5. Educational Game (EG)

Practice games should be listed on the page. The user should be able to return to the home page or select one of the listed games. The user should open an information page about the game in a package. This page should provide game information and allow users to enter the game by logging in. At the same time, it should be possible to return to the games made by the user with the back button.

### 2.5.1. Picture Matching Game (PMG)

When the game opens, the user should see an image with missing parts and four option buttons underneath. The correct one must be selected from the options that appear. The user must have three rights to find the correct one. If the user has made the correct choice, he/she should be able to move on to the next testing phase with the following button.

## 2.6. User Support System (USS)

Since the user support system was not yet integrated into the artificial intelligence site, it could not be predicted and tested.

# 3. Item Pass/Fail Criteria

To be successful in this project, our pages should work with high accuracy and suggest user templates.

## 3.1. Exit Criteria

* 100% of the test cases are executed 
* All High and Medium Priority test cases passed.
 
# 4. TEST DESIGN SPECIFICATION

## 4.1. User Interface (UI)

### 4.1.1. Subfeatures to be Tested

#### 4.1.1.1. Login Button (UI.LB)
When the user clicks this button, they should be directed to the Main Page.

#### 4.1.1.2. Home Button (UI.HB)
When the user clicks on the Home Button, the user should be able to return to the Main Page.

#### 4.1.1.3. Create Account Button (UI.CAB)
When the user presses this button, they should be directed to the Register Page.

#### 4.1.1.4. Register Button (UI.RB)
It should be directed to the Agreement Page, keeping the user information.

#### 4.1.1.5. Register Agreement Button (UI.RAB)
The user must register and be directed to the Login Page.

#### 4.1.1.6. Forgot Password Button (UI.FPB)
The user should be directed to the Forgot Password Page.

#### 4.1.1.7. Send E-mail Button (UI.SMB)
The link/code sent to your e-mail should be directed to the Main Page.

#### 4.1.1.8. Profile Button (UI.PB)
The user should be directed to the Profile Page, where profile information is displayed.

#### 4.1.1.9. Profile Save Button (UI.PSB)
This button records the updated parts on the Profile Page and gives a Warning.

#### 4.1.1.10. Diagnostic Test Button (UI.DTB)
The user should be directed to the Privacy Consent page before starting the Diagnostic Test.

#### 4.1.1.11. Test Agreement Button (UI.TAB)
User Privacy Consent must be obtained.

#### 4.1.1.12. Educational Game Button (UI.EGB)
You should be directed to the page where Practice Games are listed.

#### 4.1.1.13. Start Game Button (UI.SGB)
It should be directed to the page of the game to be played.

#### 4.1.1.14. Chat Box Button (UI.CBO)
The user should ask any question that comes to mind here.

#### 4.1.1.15. Continue Button (UI.CB)
The user should be directed to the next stage of the game/test.


## 4.2. Test Cases
Here is a list of all the test cases related to this feature.

## 4.3. Detailed Test Cases

### 4.3.1. UI.LB.01
| TC_ID | UI.LB.01 |
|-------|-----------|
| **Purpose** | The user enters the registered e-mail and password. |
| **Requirements** | - |
| **Priority** | Critical (C). |
| **Established Time Needed** | 1 Minute |
| **Dependency** | The user should be registered. |
| **Setup** | Internet connection must be provided. |
| **Procedure** | [A01] Open the application.<br>[A02] Enter your valid e-mail address.<br>[A03] Enter your valid password.<br>[A04] Click on the “Login” button. |
| **Expected Result** | [V01] Observe that the login is successful and the main page appears. |
| **Cleanup** | Restart the application |

### 4.3.2. UI.HB.01
| TC_ID      | UI.HB.01       |
|------------|----------------|
| **Purpose**        | The user returns to the Main Page.  |
| **Requirements**   | -              |
| **Priority**       | High (H).       |
| **Established Time Needed** | 1 Minute       |
| **Dependency**     | The user must be logged in to the application. |
| **Setup**          | Internet connection must be provided. |
| **Procedure**      | [A01] Click on the 'Home' button.   |
| **Expected Result** | [V01] Observe that redirected to the Home Page. |
| **Cleanup**        | Restart the application.   |

### 4.3.3.  UI.CAB.01   
| TC_ID      | UI.CAB.01            |
|------------|----------------------|
| **Purpose**        | The user is directed to the registration screen by pressing the 'Create Account' button. |
| **Requirements**   | UI.LB.01           |
| **Priority**       | High (H).          |
| **Established Time Needed** | 1 Minute         |
| **Dependency**     | The 'Login' page is required to access the button. |
| **Setup**          | Internet connection must be provided. |
| **Procedure**      | [A01] Open the application.<br>[A02] Click the “Create Account” button. |
| **Expected Result** | [V01] Observe that directed to the registration page. |
| **Cleanup**        | Restart the application.  |

### 4.3.4. UI.RB.01    
| TC_ID      | UI.RB.01                                      |
|------------|-----------------------------------------------|
| **Purpose**        | The user starts the registration process by entering the user name, surname, e-mail, password, password confirmation, age, and gender information. The user is directed to the privacy agreement page to confirm registration. |
| **Requirements**   | UC.CAB.01                                   |
| **Priority**       | Critical (C).                               |
| **Established Time Needed** | 1 Minute                         |
| **Dependency**     | The user registration form must be filled out. |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [V01] Open the registration form.<br>[A02] Enter the required information (name, surname, email, password, password confirmation, age, gender).<br>[A03] Click the 'Register' button. |
| **Expected Result** | [V01] Observe that redirected to the privacy agreement page. |
| **Cleanup**        | Restart the application.                    |

### 4.3.5. UI.RAB.01    
| TC_ID      | UI.RAB.01                                       |
|------------|-------------------------------------------------|
| **Purpose**        | After filling in the information on the registration page, the user gives privacy consent and is directed to the login page when the confirmation is successful. |
| **Requirements**   | UI.RB.01                                      |
| **Priority**       | Critical (C).                                 |
| **Established Time Needed** | 1 Minute                           |
| **Dependency**     | The user must have completed the registration form and clicked the 'Register' button. |
| **Setup**          | Internet connection must be provided.         |
| **Procedure**      | [V01] The privacy confirmation page opens.<br>[A01] Enter the privacy check box.<br>[A02] Click the 'Confirm' button. |
| **Expected Result** | [V02] Observe that redirected to the login page. |
| **Cleanup**        | Restart the application.                      |

### 4.3.6. UI.FPB.01
| TC_ID      | UI.FPB.01                                     |
|------------|-----------------------------------------------|
| **Purpose**        | The user is directed to the password reset page by clicking the 'Forgot Password' button. |
| **Requirements**   | UI.LB.01                                    |
| **Priority**       | Critical (C).                               |
| **Established Time Needed** | 1 Minute                         |
| **Dependency**     | The user must be on the login page.        |
| **Setup**          | Internet connection must be provided.      |
| **Procedure**      | [A01] Open the login page.<br>[A02] Click on the 'Forgot Password' button. |
| **Expected Result** | [V02] Observe that directed to the forgot password page. |
| **Cleanup**        | Restart the application.                    |

### 4.3.7. UI.SMB.01
| TC_ID      | UI.SMB.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | Once the user is redirected to the 'Forgot Password' page, the user enters a valid email address and presses the 'Send Email' button. If the email address is registered, the user will be sent password reset instructions via email and notified with a message. |
| **Requirements**   | UI.FPB.01                                     |
| **Priority**       | Critical (C).                                |
| **Established Time Needed** | 3 Minutes                        |
| **Dependency**     | The user should be on the 'Forgot Password' page. |
| **Setup**          | Internet connection must be provided.        |
| **Procedure**      | [A01] Open the 'Forgot My Password' page.<br>[A02] Enter a valid email address.<br>[A03] Click the 'Send Email' button. |
| **Expected Result** | [V01] Observe that received the confirmation message that the email was sent. |
| **Cleanup**        | Restart the application.                     |

### 4.3.8. UI.PB.01
| TC_ID      | UI.PB.01                                      |
|------------|-----------------------------------------------|
| **Purpose**        | The user is directed to the profile page by clicking the 'Profile' button on the Home Page. |
| **Requirements**   | -                                           |
| **Priority**       | Medium (M).                                 |
| **Established Time Needed** | 1 Minute                         |
| **Dependency**     | The user must be on the Main Page.         |
| **Setup**          | Internet connection must be provided.      |
| **Procedure**      | [A01] Open the Home Page.<br>[A02] Click on the 'Profile' button. |
| **Expected Result** | [V01] Observe that the user is redirected to the profile page. |
| **Cleanup**        | Return to the main page.                   |

### 4.3.9. UI.PSB.01
| TC_ID      | UI.PSB.01                                     |
|------------|-----------------------------------------------|
| **Purpose**        | When the user updates any information after viewing the name, surname, e-mail, age, gender, and diagnosis results on the profile page, the user presses the 'OK' button and receives a warning that it has been saved. |
| **Requirements**   | UI.PB.01                                    |
| **Priority**       | High (H).                                   |
| **Established Time Needed** | 1 Minute                        |
| **Dependency**     | The user must be on the profile page, and at least one information must be updated. |
| **Setup**          | Internet connection must be provided.      |
| **Procedure**      | [A01] Open the Profile page.<br>[A02] Update the required information (name, surname, email, age, gender, etc.).<br>[A03] Click the 'OK' button. |
| **Expected Result** | [V01] Observe the warning message that the information has been successfully saved. |
| **Cleanup**        | Return to the main page.                  |

### 4.3.10. UI.DTB.01
| TC_ID      | UI.DTB.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | By clicking the 'Diagnostic Test' button from the Main Page, the user is directed to the Diagnostic Test Confirmation page. |
| **Requirements**   | -                                            |
| **Priority**       | Medium (M).                                  |
| **Established Time Needed** | 1 Minute                          |
| **Dependency**     | The user must be on the Main Page.          |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [A01] Open the Main Page.<br>[A02] Click on the 'Diagnostic Test' button.<br>[A03] Click the 'OK' button. |
| **Expected Result** | [V01] Observe that directed to the Diagnostic Test Agreement page. |
| **Cleanup**        | Restart the application.                     |

### 4.3.11. UI.TAB.01
| TC_ID      | UI.TAB.01                                       |
|------------|-------------------------------------------------|
| **Purpose**        | By clicking the 'Confirm' button on the Diagnostic Test Agreement page, the user is directed to the information page about the first test game. |
| **Requirements**   | UI.DTB.01                                     |
| **Priority**       | High (H).                                     |
| **Established Time Needed** | 1 Minute                           |
| **Dependency**     | The user must be on the Diagnostic Test Agreement page and provide privacy consent. |
| **Setup**          | Internet connection must be provided.         |
| **Procedure**      | [A01] Open the Diagnostic Test Agreement page.<br>[A02] Click on the privacy check box.<br>[A03] Click the ‘Agree’ button. |
| **Expected Result** | [V01] Observe that directed to the information page about the first test game information page. |
| **Cleanup**        | Return to the main page.                      |

### 4.3.12. UI.EGB.01
| TC_ID      | UI.EGB.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | The user is directed to the Educational Games page by clicking the 'Educational Games' button from the Main Page. |
| **Requirements**   | -                                            |
| **Priority**       | Medium (M).                                  |
| **Established Time Needed** | 1 Minute                          |
| **Dependency**     | The user must be on the Main Page.          |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [A01] Open the Home Page.<br>[A02] Click on the 'Educational Games' button. |
| **Expected Result** | [V01] Observe redirected to the Educational Games page. |
| **Cleanup**        | Restart the application                      |

### 4.3.13. UI.SGB.01
| TC_ID      | UI.SGB.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | The user is directed to the page of the selected game by pressing the 'Start Test' button from the page where game/test information is given. |
| **Requirements**   | -                                            |
| **Priority**       | Critical (C).                                |
| **Established Time Needed** | 1 Minute                          |
| **Dependency**     | The user must be on the game/test information page. |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [V01] The game/test information page should be displayed.<br>[A01] Click the 'Start Test' button. |
| **Expected Result** | [V02] Observe that redirected to the relevant game page. |
| **Cleanup**        | Return to the main page.                     |

### 4.3.14. UI.CB.01
| TC_ID      | UI.CB.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | The user is directed to the next level of the game by pressing the 'Continue' button while in the game/test. |
| **Requirements**   | -                                            |
| **Priority**       | High (H).                                    |
| **Established Time Needed** | 1 Minute                          |
| **Dependency**     | The user must be in the game/test.          |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [V01] The game/test should be displayed.<br>[A01] Click the 'Continue' button. |
| **Expected Result** | [V02] Observe that you are directed to the next level of the game. |
| **Cleanup**        | Return to the main page.                     |


### 4.3.15. UI.CBO.01
| TC_ID      | UI.CBO.01                                      |
|------------|------------------------------------------------|
| **Purpose**        | The chat box button quickly and easily answers users' questions. It enhances user experience and offers instant help. |
| **Requirements**   | -                                            |
| **Priority**       | Medium (M).                                    |
| **Established Time Needed** | 1 Minute                          |
| **Dependency**     | The user must be in applicaiton.          |
| **Setup**          | Internet connection must be provided.       |
| **Procedure**      | [A01]  Click on the 'Home' button.           |
| **Cleanup**        | Restart the applicaiton.                     |











            
# 6. REFERENCES
[1]Software Requirement Description(SRS)
[2]Software Design Description(SDD)
[3]https://www.figma.com/file/kGOsA0EtRd6LQwFLSeDXrZ/Untitled?type=design&node-id=4%3A26&mode=design&t=CrPbPjA1bmSXGfHG-1
















   