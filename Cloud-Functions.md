# Cloud Functions

Sometimes, Thunkable blocks are not enough. Advanced processing or some advanced algorithms might be needed in the app.  
Thankfully there's a way to do that. Thunkable allows us to reach to those advanced functions by using what is called a cloud function with Firebase.  


## What are they
In more details. We can code a function that implements that algorithm that we want to use in our app. Then we make the function into a cloud function by importing the correct modules that allow us to interact with firebase's system and use its web port to receive web requests. Once the function is ready we can deploy it on Firebase's cloud to run on. Making it a cloud function , or a web API.  


## Cloud Functions we're using

## Levinshtein's distance function

This function implements the Levinshtein's distance algorithm to calculate the distance between what the user is typing and the original prompt.  
The distance is how many addition, deletions or substitutions are needed to get one string to match the other.   

### Generate Leaderboard

The generate leaderboard function parses the whole database searching iterating over each user and their score in the current day. Once it's done, it sorts the results based on the score, and then returnb a JSON object that represents the leaderboard to be added to the database and displayed in the database screen.  
