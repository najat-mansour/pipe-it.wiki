# Users 

### Create User (Register)
* **URL**: `POST /users/`
* **Request Body:**
```json
{
    "firstName": "Najat",
    "lastName": "Mansour",
    "username": "najat-mansour",
    "email": "mansournajat7@gmail.com",
    "password": "Najat12003#"
}
```
* **Responses:**
    * 201 Created 
    ```json
    {
        "id": "user-uuid",
        "firstName": "Najat",
        "lastName": "Mansour",
        "username": "najat-mansour",
        "email": "mansournajat7@gmail.com"
    }
    ```
    * 400 Bad Request 
    ```json
    {
        "error": "Username is already existed!"
    }
    ```
    ```json
    {
        "error": "Email is already existed!"
    }
    ```
    ```json
    {
        "error": "Weak Password!"
    }
    ```
    
### Login 
* **URL**: `POST /users/login`
* **Request Body:**
```json
{
    "username": "najat-mansour",
    "password": "Najat12003#"
}
```
* **Responses:**
    * 200 OK
    ```json
    {
        "token": "jwt-token",
        "refreshToken": "refresh-token",
        "id": "user-uuid",
        "firstName": "Najat",
        "lastName": "Mansour",
        "username": "najat-mansour",
        "email": "mansournajat7@gmail.com"
    }
    ```
    * 401 Unauthorized 
    ```json 
    {
        "error": "Invalid username!"
    }
    ```
    ```json 
    {
        "error": "Wrong password!"
    }
    ```
### Get All Users
* **URL**: `GET /users/`
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    [
        {
            "id": "user-uuid",
            "firstName": "Najat",
            "lastName": "Mansour",
            "username": "najat-mansour",
            "email": "mansournajat7@gmail.com"
        }
    ]
    ```
    * 404 Not Found
    ```json
    {
        "error": "No users found!"
    }
    ```

### Get User By ID
* **URL**: `GET /users/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the user
* **Request Body**: None
* **Responses:**
    * 200 OK
    ```json
    {
        "id": "user-uuid",
        "firstName": "Najat",
        "lastName": "Mansour",
        "username": "najat-mansour",
        "email": "mansournajat7@gmail.com"
    }
    ```
    * 404 Not Found
    ```json
    {
        "error": "User not found!"
    }
    ```

### Update User 
* **URL**: `PATCH /users/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the user
* **Request Headers:**
    * `Authorization` (string, required): Bearer JWT Token
* **Request Body:**
```json
{
    "firstName": "Najat",
    "lastName": "Mansour",
    "username": "najat-mansour",
    "email": "mansournajat7@gmail.com",
    "password": "Najat12003#"
}
```
>[!NOTE] All the fields are optional.
* **Responses:**
    * 200 OK
    ```json 
    {
        "id": "user-uuid",
        "firstName": "Najat",
        "lastName": "Mansour",
        "username": "najat-mansour",
        "email": "mansournajat7@gmail.com"
    }
    ```
    * 400 Bad Request 
    ```json
    {
        "error": "Invalid user ID!"
    }
    ```
    ```json 
    {
        "error": "Username is already existed!"
    }
    ```
    ```json 
    {
        "error": "Email is already existed!"
    }
    ```
    ```json 
    {
        "error": "Weak Password!"
    }
    ```
    ```json
    {
        "error": "User not found!"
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
    
### Forget Password
* **URL**: `POST /users/`
* **Request Body:**
```json
{
    "firstName": "Najat",
    "lastName": "Mansour",
    "username": "najat-mansour",
    "email": "mansournajat7@gmail.com",
    "password": "Najat12003#"
}
```
* **Responses:**
    * 200 OK
    ```json
    {
        "message": "Your new password is sent via email!"
    }
    ```
    * 400 Bad Request
    ```json
    {
        "error": "User not found!"
    }
    ```
    ```json
    {
        "error": "The sent email doesn't match your registered one!"
    }
    ```
    
### Delete User
* **URL**: `DELETE /users/:id`
* **Params:**
    * `id` (string, required): The unique identifier of the user
* **Request Headers:**
    * `Authorization` (string, required): Bearer JWT Token
* **Request Body**: None
* **Responses:**
    * 204 No Content
    * 400 Bad Request
    ```json
    {
        "error": "Invalid user ID!"
    }
    ```
    ```json
    {
        "error": "User not found!"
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