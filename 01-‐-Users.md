### <mark>Create User (Register)</mark>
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
    
### <mark>Login</mark> 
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
### <mark>Get All Users</mark>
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

### <mark>Get User By ID</mark>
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

### <mark>Update User</mark> 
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
> All the fields in the request body are optional.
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
    
### <mark>Forget Password</mark>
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
    
### <mark>Delete User</mark>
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