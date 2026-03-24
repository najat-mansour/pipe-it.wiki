### <mark>Refresh Token</mark>
* **URL**: `POST /refresh-tokens/refresh`
* **Request Headers:**
    * `Authorization` (string, required): Bearer Refresh Token
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    {
        "token": "jwt-token"
    }
    ```
    * 401 Unauthorized
    ```json
    {
        "error": "Invalid refresh token!"
    }
    ```

### <mark>Revoke Token</mark>
* **URL**: `POST /refresh-tokens/revoke`
* **Request Headers:**
    * `Authorization` (string, required): Bearer Refresh Token
* **Request Body**: None
* **Responses:**
    * 204 No Content
    * 401 Unauthorized
    ```json
    {
        "error": "Invalid refresh token!"
    }
    ```