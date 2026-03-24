### <mark>Create Task</mark>
* **URL**: `POST /tasks/:source`
* **Params:**
    * `source` (string, required): The source/webhook source identifier
* **Request Body:**
##### For TRANSLATION Action:
```json
{
    "text": "text to be translated",
    "destLanguage": "ar"
}
```

##### For SUMMARIZATION Action:
```json
{
    "text": "text to be summarized"
}
```

##### For WEATHER-QUERY Action:
```json
{
    "city": "Nablus"
}
```
##### For TODAY-MATCHES Action:
```
Payload isn't required
```

* **Responses:**
    * 201 Created
    ```json
    {
        "id": "task-uuid",
        "payload": {
            "text": "This is one of the most intresting prokjects I did",
            "destLanguage": "ar"
        },
        "status": "CREATED",
        "createdAt": "2026-03-24T23:50:48.028Z",
        "processedAt": null,
        "deliveries": [
            {
                "id": "delivery-uuid",
                "subscriberId": "subscriber-uuid",
                "status": "NOT_DELIVERED",
                "attemptsNumber": 0,
                "deliveredAt": null
            }
        ],
        "webhook": {
            "id": "webhook-uuid",
            "source": "najat",
            "action": "TRANSLATION",
            "subscribers": [
                {
                    "id": "subscriber-uuid",
                    "url": "subscriber-url"
                }
            ],
            "user": {
                "id": "user-uuid",
                "firstName": "Najat",
                "lastName": "Mansour",
                "username": "najat-mansour",
                "email": "mansournajat7@gmail.com"
            }
        }
    }
    ```
    * 400 Bad Request
    ```json
    {
        "error": "Invalid request body!"
    }
    ```

### <mark>Get All Tasks</mark>
* **URL**: `GET /tasks/`
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    [
        {
            "id": "task-uuid",
            "payload": {
                "text": "text to be summarized",
                "destLanguage": "ar"
            },
            "status": "FINISHED",
            "createdAt": "2026-03-24T23:50:48.028Z",
            "processedAt": "2026-03-24T21:50:48.643Z",
            "deliveries": [
                {
                    "id": "delivery-uuid",
                    "subscriberId": "subscriber-uuid",
                    "status": "SUCCESS",
                    "attemptsNumber": 1,
                    "deliveredAt": "2026-03-24T21:50:49.061Z"
                }
            ],
            "webhook": {
                "id": "webhook-uuid",
                "source": "najat",
                "action": "TRANSLATION",
                "subscribers": [
                    {
                        "id": "subscriber-uuid",
                        "url": "subscriber-url"
                    }
                ],
                "user": {
                    "id": "user-uuid",
                    "firstName": "Najat",
                    "lastName": "Mansour",
                    "username": "najat-mansour",
                    "email": "mansournajat7@gmail.com"
                }
            }
        }
    ]
    ```
    * 404 Not Found
    ```json
    {
        "error": "No tasks found!"
    }
    ```

### <mark>Get Task By ID</mark>
* **URL**: `GET /tasks/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the task
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    {
        "id": "task-uuid",
        "payload": {
            "text": "text to be summarized",
            "destLanguage": "ar"
        },
        "status": "FINISHED",
        "createdAt": "2026-03-24T23:50:48.028Z",
        "processedAt": "2026-03-24T21:50:48.643Z",
        "deliveries": [
            {
                "id": "delivery-uuid",
                "subscriberId": "subscriber-uuid",
                "status": "SUCCESS",
                "attemptsNumber": 1,
                "deliveredAt": "2026-03-24T21:50:49.061Z"
            }
        ],
        "webhook": {
            "id": "webhook-uuid",
            "source": "najat",
            "action": "TRANSLATION",
            "subscribers": [
                {
                    "id": "subscriber-uuid",
                    "url": "subscriber-url"
                }
            ],
            "user": {
                "id": "user-uuid",
                "firstName": "Najat",
                "lastName": "Mansour",
                "username": "najat-mansour",
                "email": "mansournajat7@gmail.com"
            }
        }
    }
    ```
    * 404 Not Found
    ```json
    {
        "error": "Task not found!"
    }
    ```

### <mark>Result being delivered to subscriners</mark>
##### SUMMARIZATION Action:
```json 
{
    "summarizedText": "summarized-text"
}
```
##### TRANSLATION Action:
```json 
{
    "translatedText": "translated-text"
}
```
##### WEATHER-QUERY Action:
```json 
{
    "temperature": 14;
    "weather": "Rainy";
    "windSpeed": 4.3;
    "snow": 0;
}
```
##### TODAY-MATCHES Action:
```json
{
  "league": {
    "name": "Premier League",
    "country": "England",
    "round": "Round 8"
  },
  "venue": {
    "name": "Old Trafford",
    "city": "Manchester"
  },
  "teams": {
    "home": {
      "name": "Manchester United",
      "logo": "home-team-logo-url",
      "goals": 2,
      "penalty": null
    },
    "away": {
      "name": "Liverpool",
      "logo": "away-team-logo-url",
      "goals": 1,
      "penalty": null
    }
  },
  "status": {
    "long": "Match Finished",
    "elapsed": 90,
    "extra": 4
  },
  "referee": "Michael Oliver"
}
```
```json 
{
    "message": "No today's matches found in your favorite leagues!"
}
```


### <mark>Status Enums</mark>
##### Task Status Values
* `CREATED` - Task has been created and is waiting to be processed.
* `IN_PROCESS` - Task is currently being processed.
* `FINISHED` - Task processing is completed.

##### Delivery Status Values
* `NOT_DELIVERED` - Delivery has not been attempted yet.
* `SUCCESS` - Delivery was successful.
* `FAILED` - Delivery failed. 