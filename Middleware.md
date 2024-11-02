This Node.js middlewares are a permission-checking modules designed for role-based access control in an Express.js application. By verifying the validity of a JSON Web Token (JWT) and checking user roles, it selectively grants access to specific routes and actions based on the user's role. This middleware enables secure access control for routes by ensuring that users have the correct permissions before accessing protected resources.

# **Middleware**: **checkPermissions**:

## **Features**:

1.##  **Token Verification:**

Checks for the presence of a JWT in the request's authorization header.
Strips the "Bearer " prefix if present, leaving only the token itself.
Verifies the token using a predefined secret key (in this example, '789'). If the token is invalid or expired, the middleware denies access.

2. ## **User Role-Based Access Control:**
Retrieves the user's role from the token payload and grants or denies access to routes based on specific permissions for each role.

3. ## **Role-Specific Permissions:**
* **Admin**: Almost Full access to all routes, as this role is granted unrestricted permissions.
* **Owner**: Limited permissions, with access to:
* Viewing all items and specific item details.
* Adding, updating, and deleting their items.
* Viewing and updating their profile.
* Specific booking management routes.
* **User**: Restricted permissions, allowing access to:
* Browsing items, filtering, and viewing specific item details.
* Profile viewing and updates.
* Limited booking actions, including creating, updating, and deleting their own bookings.
* Submitting and managing reviews. 

4. ## **Access Denial for Unauthorized Actions**:

If a user with a restricted role attempts to access a route outside their permissions, the middleware responds with a "403 Access Denied" status and an error message.

# **Middleware**: **logisticsPermissions**: 
In addition to checkPermissions, another middleware named logisticsPermissions provides access control for specific logistics-based actions, especially for admin and delivery roles.

1.## **Token Verification**:

Similar to checkPermissions, it verifies the JWT token from the authorization header using the secret key '789'.
If the token is missing or invalid, it denies access.

2.## **Role-Specific Permissions**:

**Admin and Delivery**: Only users with admin or delivery roles are granted permission to execute logistics-related actions.
If a user with any other role attempts to perform a restricted action, they are denied access with a 403 response.


