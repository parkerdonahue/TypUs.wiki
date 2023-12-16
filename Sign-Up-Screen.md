## Frontend
The sign up screen of the Typus app is where users are greeted with the option of signing up for or signing into their Typus account. When accessing the app for the first time, they will be met with the following screen: 

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/b1b2acc1-2bf6-4616-8192-5be036dad667" alt="defaultscreen" width="300"/>

From here, the user can see 3 text inputs and 4 buttons they can interact with. 


### Signing up or in
The text boxes are used to either create an account or sign into a pre-existing account, which depends on the state of another button. To sign up for an account, a user must input a valid email address that can be verified via Google Firebase, which acts as the backend for many parts of our app's services. Aside from a valid email, the password text box must match with the confirmation password textbox in order to create a valid password. After all 3 text inputs are complete and the user hits the "Sign Up" button, the user will be sent an email to the given address to verify the email. Once that is complete, the user must hit the "Sign In Instead" button, which will change the screen to something similar to the following:

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/d8251d3d-53f4-482e-950b-640a77ce9f23" alt="signinscreen" width="300"/>

After hitting the button, the confirmation text box is gone, and the "Sign Up" button is replaced with "Sign In" and "Sign In Instead" is replaced with "Sign Up Instead", essentially switching places. Hitting the "Sign In" button with an existing account and valid credentials will cause the user to navigate to the profile screen, signing them into the app.

There is also a "Save Details" switch which takes advantage of Thunkable's stored variables, meaning that if the switch is set to true, the information in the email and password inputs will be saved onto the device and accessible every time as long as the cache isn't cleared. The implementation of this system can be seen in the code below:

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/e7b18034-d8c3-4e61-9186-513fae8862ee" alt="signupindetails"/>



