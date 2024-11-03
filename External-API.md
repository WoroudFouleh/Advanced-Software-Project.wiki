# External APIs Documentation

## 1. `getGeoLocation` API

### Overview
The `getGeoLocation` function retrieves geolocation data based on an IP address, leveraging the Positionstack API to return latitude, longitude, city, and country details.

### Prerequisites
- Install `axios` for HTTP requests.
- Set up a `.env` file with your Positionstack API key.

### Usage
```javascript
const { getGeoLocation } = require('../models/LogisticsTemp');

getGeoLocation('IP_ADDRESS')
    .then(location => console.log(location))
    .catch(error => console.error(error));
```

### Environment Variables
- **POSITIONSTACK_API_KEY**: Your Positionstack API key for authorization.

### Function Details
- **Parameters**:
  - `ip` (String): The IP address to geolocate. For '::1' or '127.0.0.1' (localhost), a default IP (`8.8.8.8`) is used for testing.
- **Return Value**:
  - An object containing `latitude`, `longitude`, `city`, and `country`.
- **Error Handling**:
  - Logs errors encountered during data retrieval and throws the error for external handling.

### Example Response
```json
{
    "latitude": 37.7749,
    "longitude": -122.4194,
    "city": "San Francisco",
    "country": "United States"
}
```

---
## 2. `sendNotification` API

### Overview
The `sendNotification` function sends an email notification to a user, using `nodemailer` and retrieving the user's email from a database.

### Prerequisites
- Install `nodemailer` for email functionality.
- Configure a database connection in the `db` file.
- Add your email credentials to the `.env` file.

### Usage
```javascript
const { sendNotification } = require('../models/LogisticsTemp');

sendNotification(userId, 'Your message here')
    .then(() => console.log('Notification sent'))
    .catch(error => console.error(error));
```

### Environment Variables
- **EMAIL_USER**: Your email address (used as the sender).
- **EMAIL_PASS**: The password for the sender's email account.

### Function Details
- **Parameters**: 
  - `userId` (Integer): The ID of the user to whom the notification will be sent.
  - `message` (String): The content of the email notification.
- **Database Query**:
  - Retrieves the user’s email by `userId` from the `users` table in the database.
- **Error Handling**:
  - Logs any errors encountered if issues occur during email sending.

### Example Workflow
1. Fetch the user’s email from the database using `userId`.
2. Compose the email with the provided message.
3. Send the email using SMTP configured with `nodemailer`.

### Example Output
Logs a success message if the email is sent, or an error message if any issues occur.

---
## 3. `processPayment` API

### Overview
The `processPayment` function processes a payment for a logistics service using Stripe and sends a notification email if the payment method is 'visa'.

### Prerequisites
- Install the `stripe` library.
- Add `STRIPE_SECRET_KEY` to your `.env` file.
- Ensure `paymentNotification` is properly implemented to send email notifications.

### Usage
```javascript
const { processPayment } = require('../models/LogisticsTemp');

app.post('/payment', processPayment);
```

### Environment Variables
- **STRIPE_SECRET_KEY**: Your Stripe API key for processing payments.

### Function Details
- **Endpoint**: `POST /payment`
- **Parameters**:
  - `logisticsId` (Body parameter): The ID of the logistics service.
  - `paymentMethod` (Body parameter): The method of payment (`visa` or `cash`).
- **Process Flow**:
  - Fetches logistics details by `logisticsId`.
  - If `paymentMethod` is `visa`, a payment notification email is sent to the user.
  - If `paymentMethod` is `cash`, no email is sent.
- **Error Handling**:
  - Returns a 404 status if the logistics entry is not found.
  - If an error occurs during payment processing, a 500 status is returned with an error message.

### Example Request
```json
{
    "logisticsId": 123,
    "paymentMethod": "visa"
}
```

### Example Response
```json
{
    "message": "Payment successful and notification email sent."
}
```

---
