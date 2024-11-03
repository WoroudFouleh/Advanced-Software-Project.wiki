
This documentation describes the project's authentication system, which covers user registration, login, password reset, and token management using JSON Web Tokens (JWT). The system ensures secure access by encrypting passwords and enabling role-based authentication throughout the application.
1. Registration
Route: POST /register
•	Inputs:
o	Username
o	Password (hashed using bcrypt)
o	Email
o	Role
•	Process:
o	Hash the password with bcrypt.
o	Add the user to the database.
o	Respond with a success message.
2. Login
•  Route: POST /login
•	Inputs:
o	Username
o	Password
•	Process:
o	Retrieve the user from the database using the username.
o	Verify the password using bcrypt.
o	Create a JWT (JSON Web Token) including:
	User ID
	Username
	Role
o	Update or insert the token into the database.
3. Password Reset
•	Route: /request-password-reset
•	Inputs:
o	Username
•	Process:
o	Find the user in the database.
o	Generate a random token using crypto.
o	Store the token in the database.
o	Send an email containing the password reset link.
4. Resetting Password
•	Route: /reset-password
•	Inputs:
o	Password reset token
o	New password
•	Process:
o	Validate the token in the database.
o	Hash the new password using bcrypt.
o	Update the password in the database.
o	Delete the token after use.
5. Token Management
•	Update/Insert:
o	Use an SQL query to insert a new token or update an existing token for a user.
•	Find Token:
o	Query the database to check for the token’s existence.
•	Delete Token:
o	Remove the token from the database after it has been used for password reset.
File Structure
•	Controller File: authenticationController.js
o	Contains the business logic for user registration, login, and password resets.
•	Router File: authenticationRoutes.js
o	Defines authentication routes, connecting requests to the appropriate controller functions.

