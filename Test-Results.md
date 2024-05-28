# Test Results

## Tables of Test Results

| TC ID       | Requirements | Priority | Result | Scenario Description                                                                 |
|-------------|--------------|----------|--------|--------------------------------------------------------------------------------------|
| UI.LB.01    | -            | C        | Pass   | Select the "Login Button" option to log in to the application. Enter the Main Page.  |
| UI.HB.01    | -            | H        | Pass   | Select the ‘Home’ button. After selecting, return to the Main Page.                  |
| UI.CAB.01   | UI.LB.01     | H        | Pass   | By clicking the "Create New Account" button, you will be directed to the Registration Page. |
| UI.RB.01    | UI.CAB.01    | C        | Pass   | By clicking the "Register" button, you will be directed to the Registration Agreement Page.  |
| UI.RAB.01   | UI.RB.01     | C        | Pass   | By clicking the "Register Agreement" button, you will be directed to the Register Agreement Page. |
| UI.FPB.01   | UI.LB.01     | C        | Pass   | By clicking the "Forgot Password" button, the user is directed to the reset password page. |
| UI.SMB.01   | UI.FPB.01    | C        | Pass   | By clicking the "Send E-Mail" button, an e-mail is sent to change the user's password. The e-mail is directed to the "Login Page". |
| UI.PB.01    | -            | M        | Pass   | By clicking the "Profile" button, the user can see information and diagnostic test results. |
| UI.PSB.01   | UI.PB.01     | M        | Pass   | The user can save the updated information by clicking the "OK" button.               |
| UI.DTB.01   | -            | M        | Pass   | By clicking the “Diagnostic Test” button, the user is directed to the Privacy Agreement Page for the test. |
| UI.TAB.01   | UI.DTB.01    | H        | Pass   | The user confirms the privacy consent and is directed to the Test Information Page.  |
| UI.EGB.01   | -            | M        | Pass   | When the user clicks the "Educational Page" button, the user is directed to the page where the practice games are listed. |
| UI.SGB.01   | -            | C        | Pass   | The user receives the game information and is directed to the game/test page when she clicks the "Start Test" button. |
| UI.CB.01    | -            | H        | Pass   | When the user clicks on the "Continue" button, the user is directed to the next stage of the game/test. |
| UI.CBO.01    | -            | M        | Pass   |When the user asks a question about dyslexia, the answer is given. |





## Summary of Test Results

All of the test cases have been executed and evaluated.

| Priority | Number of TC’s | Executed | Passed |
|----------|----------------|----------|--------|
| Critical | 6              | 6        | 6      |
| High     | 4              | 4        | 4      |
| Medium   | 5              | 5        | 5      |


