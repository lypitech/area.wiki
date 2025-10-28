← [[Home]]

# Backend API

This page describes the different endpoint of the app to communicate with the backend

[Login](#login)

# Login


***

## Register
route: _`POST {BACKEND_URL}/user/register`_

Creates a user.

**Expected body:**
```json
{
  "email": "email@example.com",
  "password": "MyStrongPa$$w0rd",
  "nickname": "John",
  "username": "John_Doe",
}
```
**Possible responses:**

201: Created
> ```json
> {
>   "uuid": "<UUID>",
>   "email": "jane@example.com",
>   "username": "jane_doe",
>   "nickname": "Jane",
>   "profilePicture": ""
> }
> ```

400: Bad request
> ```json
> {
>   "statusCode": 400,
>   "error": "Bad Request",
>   "message": [
>       "password is not strong enough",
>       "password should not be empty"
>    ],
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```


## Login
route: _`POST {BACKEND_URL}/user/login`_

Log into an existing account.

**Expected body:**
> ```json
> {
>   "email": "john.doe@email.com",
>   "password": "Password",
> }
> ```

**Possible responses:**

201: Created
> ```json
> {
>   "uuid": "<UUID>",
>   "access_token": "<JWT>",
>   "refresh_token": "<JWT>"
> }
> ```

401: Unauthorized
> ```json
> {
>   "statusCode": 401,
>   "error": "Unauthorized",
>   "message": "Invalid credentials",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

400: Bad request
> ```json
> {
>   "statusCode": 400,
>   "error": "Bad Request",
>   "message": [
>       "password should not be empty"
>    ],
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

## Refresh 
route: _`POST {BASE_URL}/user/refresh`_

Exchange a valid refresh token for an **new** access token.

**Expected body:**
> ```json
> {
>   "refresh_token": "<JWT>"
> }
> ```

**Possible responses:**

201: Created
> ```json
> {
>   "access_token": "<JWT>"
> }
> ```

400: Bad request
> ```json
> {
>   "statusCode": 400,
>   "error": "Bad Request",
>   "message": [
>       "string must be a jwt string"
>    ],
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```


## Log out 
route: _`POST {BASE_URL}/user/logout`_

Log out.

**Expected body:**
> ```json
> {
>   "uuid": "<UUID>"
> }
> ```

**Possible responses:**
 
201: Created
> ```json
> {
>   "message": "Logged out successfully"
> }
> ```

404: Not found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not found",
>   "message": "no user with uuid <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```