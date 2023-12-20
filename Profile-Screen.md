## Frontend
Upon signing into Typus, users will enter the profile screen where they are greeted and able to either change their username, play the game, or sign out. 

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/383f1fd7-a22e-462f-af5a-40142fe7a5c1" alt="blankprofile" wid=300/>

### Change Username
Pressing on the welcome label will open up a input that allows the user to change their username, which will be reflected once the confirmation button is hit.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/7d69f3bf-ddc5-4913-af64-c1ab818477a8" alt="usernamept1" wid=300/>
<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/652adcba-bc31-40f0-bc1d-49680659930f" alt="usernamep2" wid=300/>

### Simple Buttons
Pressing on the sign out button will perform a Firebase sign out, logging the user out of their account and bringing them back to the login screen while pressing on the play button will bring the user to the game screen.

### Display Daily Results
When a user has played the game and returns to the profile screen, they will be able to see their results displayed below the buttons.
<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/937c1c1f-f474-455e-a566-831aef1f4d99" alt="usernamep2" wid=300/>

## Backend
### Initalization
When opening the screen, Thunkable looks through the Firebase real-time database to see if a user with the assigned userID exists by checking if a cloud variable with that ID exists or not. Thunkable cloud variables are sets of information that are stored in a digital space and can be accessed from any device as long as the program knows where to look. If a user doesn't have an object in the database representing them, then Thunkable will create an object under the users object that holds their username, userID, and data entries. This sets up the framework for other functions to write data into the account such as the entries for a completed prompt. If the user does already have a corresponding object in the users object, Thunkable will simply find the user's username with a cloud variable and display it.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/c57d9f57-9014-473e-a5ee-3cafcff5c255" alt="usernamep2" wid=700/>

An important note about the entries object is that it is made with another object inside of it in order to allow other objects to be created within that object. This is due to a limitation that an object assigned to null cannot have more objects assigned to them.

### Display Daily Results
In order to display the data from the completed daily entry, Thunkable looks to find if there exists a object with the current date and can e found in the entries object in the userID object in the users object. More simply, it looks for a cloud variable called "users/[userID]/entries/[date]" and if such an object exists, it will display its corresponding data on a label.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/b7444fa7-b71d-4259-88f7-5f1d4f4c06ad" alt="displayresults" wid=700/>

### Change Username
The method of changing usernames also employs a similar method of using cloud variables to access and manipulate objects. An object under the name "users/[userID]/name" is changed with a cloud variable, which is then displayed back to the user when they confirm the name change. There is also a check to make sure that nobody is allowed to set their name to white space.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/ed98cea7-2222-446e-b915-0c2d997ced2f" alt="changename" wid=600/>