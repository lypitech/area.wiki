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


# User

***

## Get All Users
route: _`GET {BASE_URL}/users`_

Retrieve all users in the system.

**Possible responses:**

200: OK
> ```json
> [
>   {
>     "uuid": "<UUID>",
>     "email": "john@example.com",
>     "username": "john_doe",
>     "nickname": "John",
>     "profilePicture": ""
>   }
> ]
> ```

---

## Get User by UUID
route: _`GET {BASE_URL}/users/:uuid`_

Retrieve a single user by their UUID.

**Possible responses:**

200: OK
> ```json
> {
>   "uuid": "<UUID>",
>   "email": "john@example.com",
>   "username": "john_doe",
>   "nickname": "John",
>   "profilePicture": ""
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No user found with uuid <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Get All Areas of a User
route: _`GET {BASE_URL}/users/:uuid/areas`_

Retrieve all areas associated with a user.

**Possible responses:**

200: OK
> ```json
> [
>   {
>     "area_uuid": "<AREA_UUID>",
>     "name": "Living Room",
>     "triggers": [],
>     "responses": []
>   }
> ]
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No areas found for user <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Get Area by UUID
route: _`GET {BASE_URL}/users/:uuid/areas/:area_uuid`_

Retrieve a specific area by its UUID for a given user.

**Possible responses:**

200: OK
> ```json
> {
>   "area_uuid": "<AREA_UUID>",
>   "name": "Living Room",
>   "triggers": [],
>   "responses": []
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No area found with uuid <AREA_UUID> for user <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Get Trigger from Area
route: _`GET {BASE_URL}/users/:uuid/areas/:area_uuid/trigger`_

Retrieve the trigger configuration for a specific area of a user.

**Possible responses:**

200: OK
> ```json
> {
>   "triggers": [
>     {
>       "id": "<TRIGGER_ID>",
>       "name": "Motion Sensor Trigger",
>       "type": "motion",
>       "status": true
>     }
>   ]
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No triggers found for area <AREA_UUID> of user <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Get Response from Area
route: _`GET {BASE_URL}/users/:uuid/areas/:area_uuid/response`_

Retrieve the response configuration for a specific area of a user.

**Possible responses:**

200: OK
> ```json
> {
>   "responses": [
>     {
>       "id": "<RESPONSE_ID>",
>       "name": "Turn on lights",
>       "type": "action",
>       "status": true
>     }
>   ]
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No responses found for area <AREA_UUID> of user <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Get User by Refresh Token
route: _`GET {BASE_URL}/users/getuser/:refreshtoken`_

Retrieve user information based on a valid refresh token.

**Possible responses:**

200: OK
> ```json
> {
>   "uuid": "<UUID>",
>   "email": "john@example.com",
>   "username": "john_doe",
>   "nickname": "John",
>   "profilePicture": ""
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No user found for the provided refresh token",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```

---

## Delete User
route: _`DELETE {BASE_URL}/users/:uuid`_

Delete a user by their UUID.

**Possible responses:**

200: OK
> ```json
> {
>   "message": "User deleted successfully"
> }
> ```

404: Not Found
> ```json
> {
>   "statusCode": 404,
>   "error": "Not Found",
>   "message": "No user found with uuid <UUID>",
>   "timestamp": "2025-10-28T10:33:50.888Z"
> }
> ```