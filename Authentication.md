Here's a structured way to document your authentication system on the wiki, with clear sections and bullet points for easy reading:

---

# Authentication System Documentation

This document provides an overview of the authentication system, which includes user registration, login, password reset, and token management using JSON Web Tokens (JWT). This system enhances security by encrypting passwords and supports role-based authentication across the application.

## 1. User Registration

- **Route**: `POST /register`
- **Inputs**:
  - Username
  - Password (hashed with bcrypt)
  - Email
  - Role
- **Process**:
  - Hash the password using bcrypt for security.
  - Add the user record to the database.
  - Respond with a success message upon successful registration.

## 2. User Login

- **Route**: `POST /login`
- **Inputs**:
  - Username
  - Password
- **Process**:
  - Retrieve user details from the database using the username.
  - Verify the entered password by comparing it with the hashed password stored in the database.
  - Create a JWT (JSON Web Token) containing:
    - User ID
    - Username
    - Role
  - Update or insert the JWT token in the database for session management.

## 3. Password Reset Request

- **Route**: `/request-password-reset`
- **Inputs**:
  - Username
- **Process**:
  - Look up the user in the database using the provided username.
  - Generate a random token for password reset using the `crypto` library.
  - Store the generated token in the database for validation.
  - Send an email to the user containing a password reset link.

## 4. Password Reset

- **Route**: `/reset-password`
- **Inputs**:
  - Password reset token
  - New password
- **Process**:
  - Validate the provided reset token with the one stored in the database.
  - Hash the new password using bcrypt to ensure security.
  - Update the user's password in the database with the new hashed password.
  - Delete the token from the database to prevent reuse.

## 5. Token Management

- **Update/Insert**: Use an SQL query to add a new token or update an existing one for a user session.
- **Find Token**: Query the database to verify if the token exists and is valid.
- **Delete Token**: Remove the token from the database after it is used for a password reset.

## File Structure

- **Controller File**: `authenticationController.js`
  - Contains the core logic for user registration, login, and password reset processes.
- **Router File**: `authenticationRoutes.js`
  - Defines the routes for authentication functions, linking each route to the appropriate controller function.

--- 

This format should be effective for your wiki page, making the information easy to understand and navigate for developers and collaborators. Let me know if you'd like further customization!