# Cloud Functions

Sometimes, Thunkable blocks are not enough. Advanced processing or some advanced algorithms might be needed in the app.  
Thankfully there's a way to do that. Thunkable allows us to reach to those advanced functions by using what is called a cloud function with Firebase.  


## What are they
In more details. We can code a function that implements that algorithm that we want to use in our app. Then we make the function into a cloud function by importing the correct modules that allow us to interact with firebase's system and use its web port to receive web requests. Once the function is ready we can deploy it on Firebase's cloud to run on. Making it a cloud function , or a web API.  


## Cloud Functions we're using

### Levinshtein's distance function

This function implements the Levinshtein's distance algorithm to calculate the distance between what the user is typing and the original prompt.  
The distance is how many addition, deletions or substitutions are needed to get one string to match the other.   

```
// Import the levenshtein distance algorithm function
function levenshteinDistance(str1, str2) {
    const m = str1.length;
    const n = str2.length;

    // Create a 2D array to store the distances
    const dp = Array.from({ length: m + 1 }, () => Array(n + 1).fill(0));

    // Initialize the array with base cases
    for (let i = 0; i <= m; i++) {
        for (let j = 0; j <= n; j++) {
            if (i === 0) {
                dp[i][j] = j;
            } else if (j === 0) {
                dp[i][j] = i;
            } else if (str1[i - 1] === str2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                dp[i][j] = 1 + Math.min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]);
            }
        }
    }

    // The bottom-right cell of the matrix contains the levenshtein distance
    return dp[m][n];
}

// Define the Cloud Function
exports.calculateLevenshteinBody = functions.https.onRequest((request, response) => {
    // Check if the request method is POST
    if (request.method !== 'POST') {
        return response.status(400).json({ error: 'Invalid request method. Use POST.' });
    }

    // Check if the request body is empty
    if (!request.body || !request.body.str || !request.body.oristr) {
        return response.status(400).json({ error: 'Missing required data in the request body.' });
    }

    // Get the "str" and "oristr" from the request body
    const { str, oristr } = request.body;

    // Calculate the levenshtein distance
    const distance = levenshteinDistance(str, oristr);

    // Send the response with the calculated distance
    response.json({ levenshteinDistance: distance });
});
```

### Generate Leaderboard

The generate leaderboard function parses the whole database searching iterating over each user and their score in the current day. Once it's done, it sorts the results based on the score, and then returns a JSON object that represents the leaderboard to be added to the database and displayed in the database screen.  

![Leaderboard](https://github.com/parkerdonahue/TypUs/blob/main/docs/leaderboard4.jpg)

```
# Welcome to Cloud Functions for Firebase for Python!
# To get started, simply uncomment the below code or create your own.
# Deploy with `firebase deploy`

from firebase_functions import https_fn
from firebase_admin import initialize_app
import json
from datetime import date

initialize_app()


@https_fn.on_request()
def generate_leaderboard(req: https_fn.Request) -> https_fn.Response:
    # grab the request body
    body = req.get_json()
    # users = read_specs(body)
    users = body['users']
    today = date.today()
    formatted_date = today.strftime("%m-%d-%Y")
    scores = separate(users, formatted_date)
    into_object = json.dumps(scores)

    return https_fn.Response(into_object)


def read_specs(json_object):
    # Import spec data into a variable   
    specs = json.load(json_object)
    return specs['users']


def separate(users, date):
    user_count = len(users)
    all = []
    for user_id, user in users.items():
        name = user.get('name') or 'No Name'

        entries = user.get('entries')
        
        today = entries.get(date)

        if today != None:
            accuracy = today.get('accuracy') or 0
            score = today.get('score') or 0
            wpm = today.get('wpm') or 0

            all.append({'name':name,'wpm': wpm,'score': score})
        else:
            all.append({'name':name,'wpm': 0,'score': 0})
        
    sorted_scores = sorted(all, key=lambda x: x['score'], reverse=True)

    scores={}
    for i in range(user_count):
        scores[i] = sorted_scores[i]

    return scores
```
