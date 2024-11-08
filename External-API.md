# External APIs Documentation
## 1. eBay API Integration

This document provides details on how to interact with eBay’s OAuth and Item Search API using the following endpoints.

### 1. Authentication - Get OAuth Token

#### Endpoint
**POST** `https://api.ebay.com/identity/v1/oauth2/token`

#### Authorization
This endpoint requires Basic Authentication.

1. In the **Authorization** tab, select **Basic Auth**.
2. For **Username**, enter your client ID (e.g., `NoorAta-advanced-PRD-6ea88fa7f-...`).
3. For **Password**, enter your client secret (e.g., `PRD-ea88fa7f0974-395a-4fa1-b423-48...`).

This will automatically generate the Authorization header in the format: `Authorization: Basic {Base64 encoded client_id:client_secret}`.

#### Headers
| Key            | Value                             |
|----------------|-----------------------------------|
| Content-Type   | application/x-www-form-urlencoded |

#### Body Parameters
| Key            | Value                    |
|----------------|--------------------------|
| grant_type     | client_credentials       |
| scope          | `https://api.ebay.com/oauth/api_scope` |

#### Response
The response includes an `access_token`, which is used to authenticate further requests to the eBay API.

**Example Response:**
```json
{
    "access_token": "v^1.1#i...",
    "expires_in": 7200,
    "token_type": "Application Access Token"
}
```

---

This `access_token` can then be used as a Bearer token in the Authorization header for subsequent requests to other eBay API endpoints, like the item search endpoint.

---
### 2. Search Items - Get Item Summary

#### Endpoint
**GET** `https://api.ebay.com/buy/browse/v1/item_summary/search?q={query}`

Replace `{query}` with the search term, such as `laptop`.

#### Headers
| Key            | Value             |
|----------------|-------------------|
| Authorization  | Bearer {access_token} |
| Content-Type   | application/json |

#### Query Parameters
- **q**: The search query. For example, `q=laptop` will search for laptops on eBay.
- **limit** (optional): Number of results to return per page.
- **offset** (optional): Specifies the starting point of the results.

#### Response
The response includes a summary of items that match the search query.

**Example Response:**
```json
{
    "href": "https://api.ebay.com/buy/browse/v1/item_summary/search?q=laptop",
    "total": 2196141,
    "itemSummaries": [
        {
            "itemId": "v1|267054800882|0",
            "title": "Dell 14\" Latitude 5401 i7-9850H 2.6GHz 32GB RAM 512GB SSD Win11 PRO",
            "leafCategoryIds": [
                "177"
            ],
            "categories": [
                {
                    "categoryId": "177",
                    "categoryName": "PC Laptops & Netbooks"
                },
                {
                    "categoryId": "58058",
                    "categoryName": "Computers/Tablets & Networking"
                },
                {
                    "categoryId": "175672",
                    "categoryName": "Laptops & Netbooks"
                }
            ],
            "image": {
                "imageUrl": "https://i.ebayimg.com/images/g/GowAAOSwwqRnK5sA/s-l225.jpg"
            },
            "price": {
                "value": "199.95",
                "currency": "USD"
            },
            "itemHref": "https://api.ebay.com/buy/browse/v1/item/v1%7C267054800882%7C0",
            "seller": {
                "username": "computercrusherrecycler",
                "feedbackPercentage": "99.1",
                "feedbackScore": 9249
            },
            "condition": "Used",
            "conditionId": "3000",
            "thumbnailImages": [
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/GowAAOSwwqRnK5sA/s-l1600.jpg"
                }
            ],
            "shippingOptions": [
                {
                    "shippingCostType": "FIXED",
                    "shippingCost": {
                        "value": "0.00",
                        "currency": "USD"
                    }
                }
            ],
            "buyingOptions": [
                "FIXED_PRICE",
                "BEST_OFFER"
            ],
            "epid": "23070309499",
            "itemWebUrl": "https://www.ebay.com/itm/267054800882?_skw=laptop&hash=item3e2db4dff2:g:GowAAOSwwqRnK5sA&amdata=enc%3AAQAJAAAA4H%2FqIbIc6o8B4%2BvpFzQyE8V0TlEcS%2FGF%2BTeKf6mztEaefeAXoMNnsqn4u0fZQr4ZnvC67d%2FWW16bHvYN3iihxVFvT3Bg5a47pNKcDwpgosYuhQWDTtYscPRwOjMxU8jr6LVWwzLUWmq0pDHbpKsHS7ebdc73rNdu9AZy8OgCfVDA3Du7XT8hndV4bndYQPbjmT0%2FOHbTp4w6hT%2BNVrHErjNztRf6PTMuP%2BAPS8gT8x0%2FGbuztazZDQPORJDZtGR8LylwyS4UtFZFs%2B%2BIpP%2Bw4y25a2wDPIMZNg%2BtP1Momk8d",
            "itemLocation": {
                "postalCode": "762**",
                "country": "US"
            },
            "additionalImages": [
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/wZAAAOSw2npnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/xZcAAOSwR8xnK5r~/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/5WsAAOSwbWJnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/iI0AAOSwyIdnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/aeUAAOSwozVnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/l2UAAOSwVWRnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/qC0AAOSweBdnK5sA/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/4LkAAOSw1DZnK5sC/s-l225.jpg"
                },
                {
                    "imageUrl": "https://i.ebayimg.com/images/g/EmUAAOSwGEBnK5sD/s-l225.jpg"
                }
            ],
            "adultOnly": false,
            "legacyItemId": "267054800882",
            "availableCoupons": false,
            "itemCreationDate": "2024-11-06T16:40:40.000Z",
            "topRatedBuyingExperience": false,
            "priorityListing": true,
            "listingMarketplaceId": "EBAY_US"
        }
    ]
}
```

---

### Usage Guide

1. **Request OAuth Token:** 
   - Send a POST request to the `/oauth2/token` endpoint with your client credentials to retrieve the `access_token`.

2. **Search for Items:**
   - Use the access token in the `Authorization` header to make a GET request to the `/item_summary/search` endpoint.
   - Adjust the `q`, `limit`, and `offset` parameters as needed for your search.

---
## 2. `getGeoLocation` API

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
## 3. `sendNotification` API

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
## 4. `processPayment` API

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
