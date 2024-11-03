
- **Password Reset**  
   Users can reset their passwords by connecting via email through the route `auth1/request-password-reset` using `nodemailer`, then set a new password through `auth1/reset-password`.

- **User Privacy and Data Security**  
   The application utilizes the `JWT` library to ensure user privacy and data security.

- **Password Encryption**  
   Passwords are encrypted using the `bcryptjs` library.

- **Deactivate Accounts**  
   Accounts can be deactivated by the admin through the route `/users/:id` or by the account owner through `api2/profile`. Users can also edit their own information.

- **Reward Points for Borrowing**  
   Users earn reward points for each borrowing transaction, and special discounts are offered based on the number of points.

- **Discount Levels Based on Points**  
   Admins set discount levels (`api/discount-levels`) based on users' reward points to determine applicable discount percentages.

- **Seasonal and Holiday Discounts**  
   The application offers seasonal and holiday discounts on borrowing prices, managed by the admin through `api/season`.

- **Statistics and Insights**  
   Admins can view user statistics, including the percentages of users, owners, and delivery personnel, as well as borrowing activity percentages by day, month, and week (`api/statistics`).

- **Shopping Cart**  
   A shopping cart feature allows users to add items for borrowing before placing an order.
