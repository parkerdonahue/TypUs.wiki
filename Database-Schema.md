Using ChatGPT 3.5, a JSON schema adhering to IETF standards has been generated and can be used to help understand how our database is formatted.
```
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "leaderboard": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "name": {
            "type": "string"
          },
          "score": {
            "type": "integer"
          },
          "wpm": {
            "type": "number"
          }
        },
        "required": ["name", "score", "wpm"]
      }
    },
    "prompts": {
      "type": "object",
      "patternProperties": {
        "^[0-9]{2}-[0-9]{2}-[0-9]{4}$": {
          "type": "string"
        }
      }
    },
    "users": {
      "type": "object",
      "patternProperties": {
        "^[a-zA-Z0-9]{32}$": {
          "type": "object",
          "properties": {
            "entries": {
              "type": "object",
              "patternProperties": {
                "^[0-9]{2}-[0-9]{2}-[0-9]{4}$": {
                  "type": "object",
                  "properties": {
                    "accuracy": {
                      "type": "number"
                    },
                    "score": {
                      "type": "integer"
                    },
                    "wpm": {
                      "type": "number"
                    }
                  },
                  "required": ["wpm"]
                }
              }
            },
            "name": {
              "type": "string"
            },
            "userID": {
              "type": "string"
            }
          },
          "required": ["entries", "name", "userID"]
        }
      }
    }
  },
  "required": ["leaderboard", "prompts", "users"]
}
```