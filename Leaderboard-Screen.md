## Frontend
The leaderboard screen is relatively simple as it only has a label that it is the leaderboard, a button to return to profile screen (sign in if not logged in), and the leaderboard formatted as a Thunkable simple list.

<img src="https://github.com/parkerdonahue/TypUs/assets/114709842/9d530666-40aa-4d77-b581-0ced9feeeb94" alt="leaderboard" wid=300 />

## Backend

### Generation of the Leaderboard
Whenever the leaderboard screen is opened, an HTTP POST is initialized for a cloud function which will take the entire database and sort the dated entries by scores, placing the highest scorer at 0, which is the highest with increasing numbers meaning lower placement. More details about this can be found in the Cloud Functions page.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/ecb0ceb9-f828-4e84-a8dd-4656a35774df)

### Fetching the Leaderboard
After the leaderboard is remade with up-to-date information, a function named "fetch" is called which creates an empty list and fills it up with the formatted entries from the leaderboard object from the database. There is also a small detail where the stored score variable is used to identify where an user placed in the leaderboard, marking them with a (YOU) tag if the scores match up. An index variable is also used to keep track of who gets assigned what rank.

![image](https://github.com/parkerdonahue/TypUs/assets/114709842/7436ce0d-7ba6-444e-b69f-90567606cc70)