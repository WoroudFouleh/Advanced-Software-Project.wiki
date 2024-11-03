
This documentation describes the project's authentication system, which covers user registration, login, password reset, and token management using JSON Web Tokens (JWT). The system ensures secure access by encrypting passwords and enabling role-based authentication throughout the application.
## 1. Registration
 Route: POST /register
###         Inputs:
*    Username
*  Password (hashed using bcrypt)
*   Email
*  Role

###     Process:
*  	Hash the password with bcrypt..
*  	Add the user to the database.
*  	Respond with a success message.
## 2. Login
  Route: POST /login
###         Inputs:
* 	Username
* 	Password
### 	Process:
*       Retrieve the user from the database using the username.
* 	Verify the password using bcrypt.
* 	Create a JWT (JSON Web Token) including:
	User ID
	Username
	Role
o	Update or insert the token into the database.
## 3. Password Reset
•	Route: /request-password-reset
### 	Inputs:
o	Username
### 	Process:
* 	Find the user in the database.
* 	Generate a random token using crypto.
* 	Store the token in the database.
* 	Send an email containing the password reset link.
##  4. Resetting Password
•	Route: /reset-password
### 	Inputs:
* 	Password reset token
* 	New password
### 	Process:
* 	Validate the token in the database.
* 	Hash the new password using bcrypt.
* 	Update the password in the database.
* 	Delete the token after use.
##  5. Token Management
•	Update/Insert:
o	Use an SQL query to insert a new token or update an existing token for a user.
•	Find Token:
o	Query the database to check for the token’s existence.
•	Delete Token:
o	Remove the token from the database after it has been used for password reset.
##  File Structure
•	Controller File: authenticationController.js
o	Contains the business logic for user registration, login, and password resets.
•	Router File: authenticationRoutes.js
o	Defines authentication routes, connecting requests to the appropriate controller functions.

