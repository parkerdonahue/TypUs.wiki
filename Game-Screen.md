## Frontend
When entering the game screen, the user is met with some buttons, an input text box, and labels. The two buttons at the top of the screen are simply navigation buttons which respectively sign out of the users account or bring them back to the profile screen. If a user has not signed in and enters the game screen via freeplay, then the profile button will bring them back to the sign in screen instead.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/760d6f3c-6b30-47e3-af5a-4d061d90e845" alt="pregame" wid=700/>

### Playing the game
When the start button at the bottom it pressed, a countdown starting from 5 will begin. At the end of this countdown when it reaches 0, a prompt will appear and the start button will be turned into a stop button. During this time, the user must type into the given input text box and match the prompt given above. Once the user input exactly matches the prompt given above, the prompt has been completed and relevant data entries regarding statistics relating to the user will be displayed.

Where there is the word "null" in the middle of gameplay, should be a number representing how many inputs away the user is from completing the prompt, but that is controlled by a webAPI call to a cloud function which cannot be previewed on Thunkable. In live gameplay, when that number reaches 0, the prompt is complete.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/e9f8e9cc-aac4-4052-a515-84541f66528b" alt="midgame" wid=700/>
<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/38f9e61e-db87-4a34-8073-c10483df6b79" alt="postgame" wid=700/>

## Backend

### Countdown and Prompt Fetching
The countdown when the "start" button is hit works through the use of decrementing a label on through a Thunkable timer, but the timer also controls other parts the game as well. When the timer hits "0," it hides elements of the screen which are no longer necessary to see and also uses a cloud variable to fetch the prompt from the "prompts" object of objects in Firebase. For example, there could exist an object in the firebase RTDB in the prompts object called {"12-31-1999":"I like beans"} which could be called by calling the date, which would return the string.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/eab7be3c-944b-46e8-a0fe-84713aacd31a" alt="postgame" wid=700/>

The "start" button also acts as a "stop" button which will prematurely end the game but return bad data; further development of this button is required.

### Gameplay
In order to determine whether the user has completed the prompt or not, a comparison is made every time the text of the input label changes and when the strings of the prompt and the input match, the finalize function is called to end the game. Aside from this, every time the text input changes, an variable called inputCount is incremented by 1, which is an important number used to help determine input accuracy.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/4e0a0d4e-0007-4404-a572-a1185a72c44d" alt="postgame" wid=700/>

To record how close the user is to completing the prompt, the function "levenshteins" is also called every input change, which will call upon a cloud function and return a number representing the levenshtein's distance between the prompt and the input text. The lower the number is to 0, the closer the user is to completing the prompt.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/65283886-69c4-4c53-ba65-decb91a37032)

### Completion
Upon completion of the prompt and calling of the finalize function, variables will be assigned values based upon the recorded statistics of the gameplay. There are 3 primary functions that return data relevant to the user being calcWPM, calcAcc, and calcScore. calcWPM takes the recorded completion time of the prompt and uses it to determine the typing speed of the user. calcAcc takes the amount of inputs from the user to complete the prompt and returns a number representing how accurate they were in regards to typing. calcScore combines WPM and accuracy alongside prompt word count to determine a score that can be compared with other users. All formulas used to determine each statistic can be found in the screenshot below.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/ab985ee4-3283-4697-b3fa-500780e8eb26)

After calculation of these pieces of data and being stored into variables, they are formatted and displayed onto the screen, while another check is made to see if the user has a valid profile in the database. If this is true, then another function is called to write the data from the current session into a dated entry in the database.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/3a89d52a-9266-4545-a0f5-564e6eb9aa68)

### Writing entries
In order to write data to an entries object in Firebase, the entries object must first exist and can be found within the user object. By making the entries object have a filler object inside of it, it is possible to add more objects inside of the entries object and then delete the filler object when it is no longer needed to hold space for other objects. Each object in the entries object is formatted as a date which has the properties of holding WPM, accuracy, and score, which represent the statistics of the gameplay session that day.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/bb14d9da-9d4a-4038-845f-77aef2cdfd40)
