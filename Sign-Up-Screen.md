## Frontend
The sign up screen of the Typus app is where users are greeted with the option of signing up for or signing into their Typus account. When accessing the app for the first time, they will be met with the following screen: 

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/b1b2acc1-2bf6-4616-8192-5be036dad667" alt="defaultscreen" width="300"/>


### Signing Up or In
The text input boxes are used to either create an account or sign into a pre-existing account, which depends on the state of another button. To sign up for an account, a user must input a valid email address that can be verified via Google Firebase, which acts as the backend for many parts of our app's services. Aside from a valid email, the password text box must match with the confirmation password textbox in order to create a valid password. After all 3 text inputs are complete and the user hits the "Sign Up" button, the user will be sent an email to the given address to verify the email. Once that is complete, the user must hit the "Sign In Instead" button, which will change the screen to something similar to the following:

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/d8251d3d-53f4-482e-950b-640a77ce9f23" alt="signinscreen" width="300"/>

After hitting the button, the confirmation text box is gone, and the "Sign Up" button is replaced with "Sign In" and "Sign In Instead" is replaced with "Sign Up Instead", essentially switching places. Hitting the "Sign In" button with an existing account and valid credentials will cause the user to navigate to the profile screen, signing them into the app.

### Save Details
There is also a "Save Details" switch which allows the user to have the information they placed into the email and password text inputs to be saved into the device, allowing them to sign into the app faster and without having to put in their credentials every time.

### Freeplay
Typus users are not required to sign into an account to play the game, rather they can press the freeplay button and immediately have access to the game screen.

## Backend
### Authentication
Regarding the profile screen, Typus takes advantage of Google Firebase's authentication system and real-time database. Information about the database can be found in its own section. Firebase authentication allows users to create profiles with their email and sign into their Typus account from any device. It also allows us to manage accounts such as resetting passwords or closing accounts, giving the us the developers total control over those who sign up for accounts.

Alongside signing up for the app, a Thunkable app variable called userID is also set to whatever the Firebase login assigns the user profile's ID to. This is a 28 character string consisting of letters and numbers and can look as such "oQeevgU270Qc6HGcv8jmHoy8PLu2". However, end users will never know what this ID is. This ID is important for writing data entries to specific users and will be brought up again in other pages where it is used.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/e7b18034-d8c3-4e61-9186-513fae8862ee" alt="signupindetails"/>

### Save Details
By taking advantage of Thunkable's stored variables, which are sets of information locally stored onto the device itself, the information in the email and password inputs will be saved onto the device and accessible is every time as long as the cache isn't cleared.

### Freeplay
Typus users are not required to sign into an account to play the game, rather they can press the freeplay button and a random ID from 1000000-9999999 will be generated for them and stored on the device. Once again, Thunkable stored variables are used to save this ID locally to the device and allow data entries to be written to an account. However, as this is ID is locally stored, users cannot access their data from freeplay if they use a different device. The app also checks if this guest ID exists in the users object and if it does not, it creates a place where the entries from this ID can be stored. This would normally be done in the profile screen, but since the freeplay button bypasses it, it must be performed whenever freeplay is hit.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/1072d871-6efe-4ec0-844e-46da4681cc90" alt="signupindetails"/>

