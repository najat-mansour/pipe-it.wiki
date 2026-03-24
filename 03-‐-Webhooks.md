### <mark>Create Webhook</mark>
* **URL**: `POST /webhooks/`
* **Request Headers:**
    * `Authorization` (string, required): Bearer JWT Token
* **Request Body:**
```json
{
    "source": "url",
    "action": "TRANSLATION",
    "subscribers": ["subscriber-url", "subscriber-url"]
}
```
* **Responses:**
    * 201 Created
    ```json
    {
        "id": "webhook-uuid",
        "source": "url",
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
    ```
    * 400 Bad Request
    ```json
    {
        "error": "Source is already found!"
    }
    ```
    ```json
    {
        "error": "Allowed actions are: SUMMARIZATION, TRANSLATION, WEATHER-QUERY and TODAY-MATCHES!"
    }
    ```
    * 401 Unauthorized
    ```json
    {
        "error": "Invalid or missing Authorization token!"
    }
    ```
    ```json
    {
        "error": "Invalid JWT token!"
    }
    ```

### <mark>Get All Webhooks</mark>
* **URL**: `GET /webhooks/`
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    [
        {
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
    ]
    ```
    * 404 Not Found
    ```json
    {
        "error": "No webhooks found!"
    }
    ```

### <mark>Get Webhook By ID</mark>
* **URL**: `GET /webhooks/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the webhook
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    {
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
    ```
    * 404 Not Found
    ```json
    {
        "error": "Webhook not found!"
    }
    ```

### <mark>Update Webhook</mark>
* **URL**: `PATCH /webhooks/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the webhook
* **Request Headers:**
    * `Authorization` (string, required): Bearer JWT Token
* **Request Body:**
```json
{
    "source": "najat",
    "action": "TRANSLATION",
    "subscribers": ["subscriner-url", "subscriber-url"]
}
```
> All fields in the request body are optional.
* **Responses:**
    * 200 OK
    ```json
    {
        "id": "webhook-uuid",
        "source": "najat",
        "action": "TRANSLATION",
        "subscribers": [
            {
                "id": "subscriner-uuid",
                "url": "subscriner-url"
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
    ```
    * 400 Bad Request
    ```json
    {
        "error": "Source is already found!"
    }
    ```
    ```json
    {
        "error": "Allowed actions are: SUMMARIZATION, TRANSLATION, WEATHER-QUERY and TODAY-MATCHES!"
    }
    ```
    * 404 Not Found
    ```json
    {
        "error": "Webhook not found!"
    }
    ```
    * 401 Unauthorized
    ```json
    {
        "error": "Invalid or missing Authorization token!"
    }
    ```
    ```json
    {
        "error": "Invalid JWT token!"
    }
    ```
    * 403 Forbidden
    ```json
    {
        "error": "You are not authorized to update this webhook!"
    }
    ```

### <mark>Delete Webhook</mark>
* **URL**: `DELETE /webhooks/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the webhook
* **Request Headers:**
    * `Authorization` (string, required): Bearer JWT Token
* **Request Body**: None
* **Responses:**
    * 204 No Content
    * 404 Not Found
    ```json
    {
        "error": "Webhook not found!"
    }
    ```
    * 401 Unauthorized
    ```json
    {
        "error": "Invalid or missing Authorization token!"
    }
    ```
    ```json
    {
        "error": "Invalid JWT token!"
    }
    ```
    * 403 Forbidden
    ```json
    {
        "error": "You are not authorized to update this webhook!"
    }
    ```