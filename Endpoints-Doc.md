## 📖 Postman Collection

To streamline API testing, you can use the Postman collection specifically created for this project. It contains all the necessary endpoints, making it easier to test and validate functionality. [Click Here](https://documenter.getpostman.com/view/15465603/2sAYdZvEV2) to access the Postman documentation.


***

## 🔐 Authentication Methods

This project supports two types of authentication:

1. **Laravel Passport** - Used for server-to-server authentication.
2. **JWT Token** - Used for user authentication.

---

## 🚀 Laravel Passport Endpoints [TUTORIAL VIDEO](https://www.loom.com/share/735afd06516b4c9db8c9acf22ae7821b?sid=9c05ac26-91d8-4392-bd45-312c44586d0f)

### 📌 Create User
**Endpoint:** `/v1/create`  
**Method:** `POST`  
**Parameters:**
- `name` (string) - User's full name.
- `email` (string) - User's email.
- `password` (string) - User's password.

**Example Response:**
```json
{
    "data": {
        "uuid": "680a65e2-7549-47a1-af0b-d8f72f68fa5f",
        "name": "Carlos Eduardo Rocha",
        "email": "carlos.rocha548@hotmail.com"
    },
    "success": true,
    "message": "User created successfully!"
}
```

---
### 📌 User Login
**Endpoint:** `/v1/login`  
**Method:** `POST`  
**Parameters:**
- `email` (string) - User's email.
- `password` (string) - User's password.

**Example Response:**
```json
{
    "data": {
        "token": "<JWT_TOKEN>",
        "type": "bearer",
        "expires_in": 7200
    },
    "success": true,
    "message": "Login successful!"
}
```

---
### 📌 Delete User (Soft Delete)
**Endpoint:** `/v1/delete`  
**Method:** `DELETE`  
**Parameters:**
- `uuid` (string) - User's unique identifier.

**Example Response:**
```json
{
    "data": [],
    "success": true,
    "message": "User deleted successfully!"
}
```

---
### 📌 Restore User
**Endpoint:** `/v1/restore`  
**Method:** `PATCH`  
**Parameters:**
- `uuid` (string) - User's unique identifier.

**Example Response:**
```json
{
    "data": {
        "uuid": "680a65e2-7549-47a1-af0b-d8f72f68fa5f",
        "name": "Carlos Eduardo Rocha",
        "email": "carlos.rocha548@hotmail.com"
    },
    "success": true,
    "message": "User restored successfully!"
}
```

---

## 🔑 JWT Token Endpoints [TUTORIAL VIDEO](https://www.loom.com/share/34832d0f8883413bbf8ed07153b93678?sid=5278c121-2629-456f-9989-51e6e0c24095)

### 📌 Get User Information
**Endpoint:** `/v1/me`  
**Method:** `GET`  
**Authentication:** Bearer Token  

**Example Response:**
```json
{
    "data": {
        "uuid": "680a65e2-7549-47a1-af0b-d8f72f68fa5f",
        "name": "Carlos Eduardo Rocha",
        "email": "carlos.rocha548@hotmail.com"
    },
    "success": true,
    "message": "User information retrieved successfully!"
}
```

---
### 📌 Update User Information
**Endpoint:** `/v1/update`  
**Method:** `PUT`  
**Authentication:** Bearer Token  
**Parameters:**
- `email` (string) - New email.
- `name` (string) - New name.

**Example Response:**
```json
{
    "data": [],
    "success": true,
    "message": "User updated successfully!"
}
```

---
### 📌 Update User Password
**Endpoint:** `/v1/update-password`  
**Method:** `PATCH`  
**Authentication:** Bearer Token  
**Parameters:**
- `current_password` (string) - User's current password.
- `new_password` (string) - New password.

**Example Response:**
```json
{
    "data": [],
    "success": true,
    "message": "Password updated successfully!"
}
```