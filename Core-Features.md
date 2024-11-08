
---

### Core Feature: Item Listings for Rent

**Feature Description**  
The "Item Listings for Rent" feature allows users to view and search for items available for rent. Items are categorized to make searching easier, and the feature includes essential operations for retrieving and filtering item listings.

---

### Components of Item Listings for Rent

#### Model (models/Items.js)
1. **getAllItems**
   - **Description**: Retrieves all items from the items table.
   - **Database Query**: Executes `SELECT * FROM items` to fetch all records.

2. **getItemById**
   - **Description**: Fetches details of a specific item by its ID.
   - **Parameters**: `id` (the identifier of the item).
   - **Database Query**: Executes `SELECT * FROM items WHERE id = ?` to fetch the item by its ID.

3. **filterItems**
   - **Description**: Filters items based on specified criteria, including category, minimum and maximum price, and availability status.
   - **Parameters**: Accepts a `filters` object with optional properties such as category, minPrice, maxPrice, and status to refine the search.
   - **Database Query**: Constructs a `SELECT` query using the provided filters to retrieve matching records.

---

#### Controller (controllers/itemController.js)

1. **getAllItems**
   - **Access Control**: Available to all user roles.
   - **Functionality**: Calls the `getAllItems` function from the model to retrieve all item records.

2. **getItemById**
   - **Access Control**: Available to all users.
   - **Functionality**: Calls the `getItemById` function from the model and validates if the item exists.

3. **filterItems**
   - **Access Control**: Available to all users.
   - **Functionality**: Calls the `filterItems` function in the model with query parameters and returns the matching items based on the provided criteria.

---

#### Routes (routes/itemRoutes.js)

1. **GET /api/items - Get All Items**
   - **Endpoint**: `/Allitems`
   - **Access Control**: Available to all roles.
   - **Description**: Retrieves a list of all available items.

2. **GET /api/items/:id - Get Item by ID**
   - **Endpoint**: `/items/:id`
   - **Access Control**: Available to all roles.
   - **Description**: Fetches the details of a specific item by its ID.

3. **GET /api/items/filter - Filter Items**
   - **Endpoint**: `/filter`
   - **Access Control**: Available to all roles.
   - **Description**: Filters items based on criteria like category, price range, and availability.


---

### Core Feature: Rental Management and Pricing

**Feature Description**  
Pricing Rules feature allows users (specifically owners and admins) to create, view, update, and delete pricing rules for items on the platform. Pricing rules help manage how items are priced based on various factors such as rental duration, seasonal pricing, or special discounts.


---

### **Pricing Rules Model **

1. **getAllPricingRules**  
   **Description:** Retrieves all pricing rules, filtering by role. Admin can see all rules, while owners can only see their own.  
   **Database Query:** `SELECT * FROM pricing_rules`  

2. **getPricingRuleById**  
   **Description:** Fetches a specific pricing rule by its ID, checking if the user is authorized to view it.  
   **Parameters:** `id` (the identifier of the pricing rule)  
   **Database Query:** `SELECT * FROM pricing_rules WHERE id = ?`  

3. **createPricingRule**  
   **Description:** Creates a new pricing rule for the logged-in owner.  
   **Parameters:** Pricing rule data (e.g., start_date, end_date, pricing model)  
   **Database Query:** `INSERT INTO pricing_rules (start_date, end_date, price_model, created_by) VALUES (?, ?, ?, ?)`  

4. **updatePricingRule**  
   **Description:** Updates an existing pricing rule if the user is authorized (either owner or admin).  
   **Parameters:** `id`, `updatedData` (fields to be updated)  
   **Database Query:** `UPDATE pricing_rules SET start_date = ?, end_date = ?, price_model = ? WHERE id = ? AND created_by = ?`  

5. **deletePricingRule**  
   **Description:** Deletes a pricing rule if the user is the owner or admin.  
   **Parameters:** `id` (the identifier of the pricing rule)  
   **Database Query:** `DELETE FROM pricing_rules WHERE id = ? AND created_by = ?`

---

### **Pricing Rules Controller**

1. **getAllPricingRules**  
   **Access Control:** Admin can view all rules, owner can view their own rules.  
   **Functionality:** Calls the `getAllPricingRules` function from the model, returning pricing rules based on user roles.

2. **getPricingRuleById**  
   **Access Control:** Available to admins and owners of the rule.  
   **Functionality:** Retrieves a specific pricing rule by ID if the user has permission.

3. **createPricingRule**  
   **Access Control:** Available to owners only.  
   **Functionality:** Creates a new pricing rule by calling the model function with provided data.

4. **updatePricingRule**  
   **Access Control:** Available to admins and the owner of the rule.  
   **Functionality:** Updates a pricing rule based on ID and provided data, ensuring proper authorization.

5. **deletePricingRule**  
   **Access Control:** Available to admins and the owner of the rule.  
   **Functionality:** Deletes the pricing rule if the user is authorized.

---

### **Pricing Rules Routes**

1. **POST /api/pricing-rules**  
   **Endpoint:** `/pricing-rules`  
   **Access Control:** Available to owners only  
   **Description:** Creates a new pricing rule for the authenticated owner.

2. **GET /api/pricing-rules**  
   **Endpoint:** `/pricing-rules`  
   **Access Control:** Admin can see all rules, owner sees only their own rules.  
   **Description:** Retrieves all pricing rules based on the user’s role.

3. **GET /api/pricing-rules/:id**  
   **Endpoint:** `/pricing-rules/:id`  
   **Access Control:** Admin or owner of the rule.  
   **Description:** Retrieves a specific pricing rule by ID.

4. **PUT /api/pricing-rules/:id**  
   **Endpoint:** `/pricing-rules/:id`  
   **Access Control:** Admin or owner of the rule.  
   **Description:** Updates an existing pricing rule by ID.

5. **DELETE /api/pricing-rules/:id**  
   **Endpoint:** `/pricing-rules/:id`  
   **Access Control:** Admin or owner of the rule.  
   **Description:** Deletes a pricing rule by ID.

---

### Core Feature: Revenue Model for Item Rentals

**Feature Description**  
The Revenue Model for Item Rentals defines how the platform generates revenue through item rentals. The platform charges a 10% fee on rental prices and includes a points-based rewards system that encourages user engagement by allowing points earned from rentals to be redeemed for future discounts.

---

### Components of the Revenue Model

#### 1. Platform Fee
- **Description**: The platform applies a 10% fee on the total rental price.
- **Calculation**:
  - **Total Rental Price** = Base Price (hourly or daily) × Rental Duration
  - **Platform Fee** = Total Rental Price × 10%

#### 2. Points Accumulation
- **Description**: Users earn reward points based on rental duration.
- **Reward Rate**: Users receive 5 points for every hour rented.
  - **Example**: A 10-hour rental would yield 50 points.

#### 3. Discount Levels
- **Description**: Users can redeem accumulated points for discounts on future rentals.
- **Calculation**:
  - **Discount Percentage** is based on points accumulated by the user.
  - A SQL query retrieves the applicable discount based on a minimum points threshold.
  - **Goal**: Encourage frequent rentals by providing varied discount levels.

#### 4. Booking Calculation Functions
- **Purpose**: Several functions handle revenue and reward calculations.
  
  - **getDiscountPercentage(userPoints, callback)**
    - **Description**: Fetches the discount percentage based on user points.
    - **Parameters**: `userPoints` (current points balance), `callback` (callback function).
  
  - **calculateTotalAndPlatformFee(startDate, endDate, basePricePerHour, basePricePerDay)**
    - **Description**: Calculates total rental cost, platform fee, and revenue based on rental duration.
    - **Parameters**:
      - `startDate` and `endDate` (booking period).
      - `basePricePerHour` or `basePricePerDay` (depending on rental type).
  
  - **updateUserPoints(userId, bookingId, durationInHours)**
    - **Description**: Updates the user's points balance post-booking.
    - **Parameters**: 
      - `userId` (ID of the user).
      - `bookingId` (unique identifier for the booking).
      - `durationInHours` (total hours booked).

#### 5. Integration with Booking Process
- **Description**: This model integrates with the booking process to ensure a smooth experience.
- **Steps**:
  - **Booking Creation**: Checks for overlapping bookings, calculates the total cost, and applies any discounts.
  - **Final Price Calculation**: The discounted final price is returned to the user after applying relevant discounts.
  - **Record Keeping**: Maintains accurate records of user bookings and reward points to ensure seamless transaction tracking and reward accumulation.

---


### Core Feature: Trust, Safety, and Verification

#### Feature Description
The "Trust, Safety, and Verification" feature enhances transaction safety and reliability by using reviews and ratings to promote responsible behavior among users. It includes mechanisms for user verification, leaving feedback, and notifying item owners of any concerns. This feature also incorporates email notifications for low ratings to encourage item upkeep and user accountability.

---

#### Components of Trust, Safety, and Verification:

**Model (models/reviewModel.js)**

- **Table Name**: `reviews`
- **Columns**:
  - `username`: STRING - Identifier for the user leaving the review.
  - `itemId`: INTEGER - ID of the item being reviewed.
  - `reviewerId`: INTEGER - Primary Key for the review entry.
  - `rating`: INTEGER - User’s rating of the item.
  - `comment`: TEXT - Feedback comment on the item.

---

**Controller (controllers/RatingController.js)**

1. **createRating**
   - **Description**: Allows users to leave a rating and review for an item. Sends an email notification to the item owner if the rating is below 3.
   - **Parameters**: `itemId` (ID of the item), `rating` (numeric rating), `comment` (feedback).
   - **Database Operations**:
     - Checks if the item exists in the `items` table.
     - Inserts a new review entry into the `reviews` table.
     - Retrieves the email of the item owner if the rating is low and sends a notification email.
   - **Access Control**: Restricted to users with the "user" role.

2. **deleteRating**
   - **Description**: Enables users to delete their review for a specific item.
   - **Parameters**: `itemId` (ID of the item being reviewed).
   - **Database Operation**: Deletes the user’s review from the `reviews` table based on username and item ID.
   - **Access Control**: Restricted to users with the "user" role.

3. **admindeleteRating**
   - **Description**: Allows admins to delete any user’s review.
   - **Parameters**: `reviewerId` (ID of the reviewer), `itemId` (ID of the item being reviewed).
   - **Database Operation**: Deletes the specified review from the `reviews` table.
   - **Access Control**: Restricted to users with the "admin" role.

4. **updateReview**
   - **Description**: Allows users to update their existing review for an item.
   - **Parameters**: `itemId` (ID of the item), `rating` (updated rating), `comment` (updated feedback).
   - **Database Operation**: Updates the rating and comment fields in the `reviews` table.
   - **Access Control**: Restricted to users with the "user" role.

5. **getAllRating**
   - **Description**: Fetches all reviews in the system for administrative review.
   - **Database Operation**: Selects and joins the `reviews` and `items` tables to retrieve all reviews.
   - **Access Control**: Restricted to users with the "admin" role.

6. **getRatingsByItemId**
   - **Description**: Retrieves all reviews for a specific item.
   - **Parameters**: `itemId` (ID of the item).
   - **Database Operation**: Joins the `reviews` and `items` tables to get details of the item and all associated reviews.
   - **Access Control**: Available to all users.

---

**Router (routes/ratingRouter.js)**

- **Routes**:
  - `POST /Review`: Calls `createRating` to add a new rating.
  - `DELETE /deletereview`: Calls `deleteRating` to remove a user's review.
  - `DELETE /admindeleteReview`: Calls `admindeleteRating` for admin to delete a review.
  - `GET /allReviews`: Calls `getAllRating` to retrieve all reviews.
  - `PUT /updatereview`: Calls `updateReview` to modify an existing review.
  - `GET /getRatingsByItemId`: Calls `getRatingsByItemId` to fetch reviews for a specific item.


---

### Core Feature: Insurance and Damage Protection

#### Feature Description
The "Insurance and Damage Protection" feature provides a layer of security for both item owners and renters by associating an insurance record with each booking. This insurance mechanism records user identification to facilitate potential claims and encourages responsible usage. Only admins can view or delete insurance records to ensure data privacy and secure handling of sensitive information.

---

#### Components of Insurance and Damage Protection

**Booking Integration (createBooking function)**

- **Key Functionality**:
  - During the booking process, users must provide an `idnumber` for insurance purposes.
  - A specific format check (`^PAL\d{4}$`) validates the `idnumber`.
  - The system checks if the user has a recent insurance record with the same ID; if so, it uses the existing `idnumber` for this booking.
  - Inserts a new insurance record associated with the booking when required.

---

**Insurance Model (models/insuranceModel.js)**

- **Table Name**: `insurance`
- **Columns**:
  - `user_id`: INTEGER - Identifier for the user.
  - `idnumber`: STRING - Unique identifier for the insurance record, provided by the user in a specific format.
  - `bookingid`: INTEGER - ID of the associated booking.

- **Model Functions**:
  - `getAllInsurance`: Retrieves all insurance records.
  - `getInsuranceByUserId`: Fetches insurance records associated with a specific user.
  - `deleteInsuranceById`: Deletes an insurance record by its ID.

---

**Insurance Controller (controllers/insuranceController.js)**

1. **getAllInsurance**
   - **Description**: Retrieves all insurance records in the system for administrative review.
   - **Access Control**: Restricted to users with the "admin" role.

2. **deleteInsuranceById**
   - **Description**: Allows an admin to delete a specific insurance record.
   - **Parameters**: `id` (ID of the insurance record to delete).
   - **Database Operation**: Deletes the specified insurance record from the `insurance` table.
   - **Access Control**: Restricted to users with the "admin" role.

3. **getInsuranceByUserId**
   - **Description**: Fetches all insurance records associated with a specific user.
   - **Parameters**: `user_id` (ID of the user).
   - **Database Operation**: Retrieves insurance records based on `user_id`.
   - **Access Control**: Restricted to users with the "admin" role.

---

**Insurance Router (routes/insuranceRoutes.js)**

- **Routes**:
  - `GET /insurance`: Calls `getAllInsurance` to retrieve all insurance records (admin only).
  - `GET /insurance/:user_id`: Calls `getInsuranceByUserId` to fetch insurance records for a specific user (admin only).
  - `DELETE /insurance`: Calls `deleteInsuranceById` to remove an insurance record by its ID (admin only).

---

### Core Feature: User Experience and Recommendations

#### Feature Description
This feature enhances the user experience by analyzing user booking patterns and providing tailored recommendations. By tracking categories of items each user frequently books, the platform can prioritize displaying items from the most booked categories, thereby improving the relevance of item suggestions for each user. 

---

#### Components of User Experience and Recommendations

**Booking Integration (createBooking function)**

- **Key Functionality**:
  - Each time a user books an item, the system updates their preferred item categories in the `user_category_orders` table.
  - This information is used to track the number of orders a user places per category and update the timestamp of their last booking within that category.

- **Database Operations**:
  - **Insert/Update User Category Order**: A query inserts a new record in `user_category_orders` or updates the `order_count` and `last_order_date` if the record already exists.

    ```javascript
    const userCategoryOrderQuery = `
        INSERT INTO user_category_orders (user_id, category, order_count, last_order_date)
        VALUES (?, ?, 1, CURRENT_TIMESTAMP)
        ON DUPLICATE KEY UPDATE
            order_count = order_count + 1,
            last_order_date = CURRENT_TIMESTAMP;
    `;
    await db.execute(userCategoryOrderQuery, [userId, category]);
    ```

---

**Item Retrieval with Recommendations (getAllItems function)**

- **Key Functionality**:
  - When retrieving items for a user, the system sorts items by the categories the user has most frequently ordered.
  - This personalized ordering of items allows the user to see items from their favorite categories first, making item browsing more relevant and efficient.

- **Database Query**:
  - A `LEFT JOIN` is performed between the `items` and `user_category_orders` tables to associate each item with the user’s `order_count` for that category.
  - Items are ordered by `order_count` in descending order, ensuring that items from frequently ordered categories appear at the top of the list.

    ```javascript
    const query = `
        SELECT items.*, COALESCE(user_category_orders.order_count, 0) AS order_count
        FROM items
        LEFT JOIN user_category_orders 
        ON items.category = user_category_orders.category AND user_category_orders.user_id = ?
        ORDER BY order_count DESC
    `;
    const [items] = await db.execute(query, [userId]);
    ```

---

**User Category Orders Table Structure**

- **Table Name**: `user_category_orders`
- **Columns**:
  - `user_id`: INTEGER - ID of the user.
  - `category`: STRING - The category of the item.
  - `order_count`: INTEGER - Tracks the number of times a user has ordered from this category.
  - `last_order_date`: TIMESTAMP - Records the last order date for this category.

---

### Core Feature: Logistics Management

The Logistics Management feature in our project enables users to handle the pickup and delivery of items efficiently. This feature provides functionality to create, view, update, delete, and retrieve logistics records based on various criteria, such as user ID and status. It also integrates payment handling and notification services for logistics updates.

#### Key Components

1. **Create Logistics**:
   - **API Endpoint**: `POST /logistics/create`
   - **Description**: Creates a new logistics entry for the user, specifying pickup and delivery locations, the delivery option (pickup or delivery), and calculating delivery fees based on distance.
   - **Parameters**: Requires `pickupLocation`, `deliveryAddress`, and `deliveryOption` (either 'pickup' or 'delivery') in the request body.
   - **Price Calculation**: If the delivery option is 'delivery', a delivery fee is calculated based on the distance between `pickupLocation` and `deliveryAddress`. The final price includes both the item price and the calculated delivery fee.

2. **View Logistics**:
   - **API Endpoint**: `GET /logistics`
   - **Description**: Retrieves all logistics records.

3. **Get Logistics by ID**:
   - **API Endpoint**: `GET /logistics/:id`
   - **Description**: Fetches a logistics record by its unique ID.

4. **Get Logistics by User ID**:
   - **API Endpoint**: `GET /logistics/user/:userId`
   - **Description**: Retrieves all logistics records associated with a specific user.

5. **Get Logistics by Status**:
   - **API Endpoint**: `GET /logistics/status/:status`
   - **Description**: Filters logistics records based on their current status (e.g., pending, in_progress, completed).

6. **Update Logistics**:
   - **API Endpoint**: `PUT /logistics/:id`
   - **Description**: Allows updating of logistics details, including pickup and delivery locations, option, and status.
   - **Notification Integration**: If the status is updated to 'in_progress', a notification is sent to the user.
   
7. **Delete Logistics**:
   - **API Endpoint**: `DELETE /logistics/:id`
   - **Description**: Deletes a logistics entry by ID.

8. **Nearby Locations**:
   - **API Endpoint**: `GET /logistics/nearby-locations`
   - **Description**: Finds nearby locations based on user-provided coordinates (latitude and longitude).

9. **Payment Processing**:
   - **API Endpoint**: `POST /logistics/pay`
   - **Description**: Processes payments for logistics entries. Supports payment methods such as Visa and cash, with notifications for Visa payments.

#### Supporting Features

- **Delivery Price Calculation**:
  - Delivery fees are dynamically calculated based on the distance between pickup and delivery locations, using numeric values extracted from the addresses.
  - A base unit price per distance is applied to determine the delivery price.

- **Role-Based Access Control**:
  - Access to logistics routes is controlled through permissions. Only users with roles `admin` or `delivery` can perform certain actions.

- **Notification Service**:
  - Notifications are sent to users when logistics statuses change to 'in_progress' or when payments are completed.

---
Based on your provided code and the table structure for pickup locations, here’s a suggested Wiki entry for the **Pickup Locations** feature:

---

### Core Feature: Pickup Location Management

#### Key Components

1. **View All Pickup Locations**:
   - **API Endpoint**: `GET /pickup-locations`
   - **Description**: Retrieves a list of all available pickup locations.
   - **Returned Data**: Each pickup location includes the following details:
     - `location_id`: Unique identifier for the pickup location.
     - `name`: Name of the pickup location (e.g., Station A, Store B).
     - `address`: Physical address of the pickup location.
     - `latitude` and `longitude`: Coordinates of the location for mapping purposes.
     - `working_hours`: Operating hours of the location (e.g., 9:00 AM - 5:00 PM).
   
2. **Assign Pickup Location to an Order**:
   - **API Endpoint**: `POST /booking/:orderId/pickup-location`
   - **Description**: Assigns a selected pickup location to an existing order by updating the order with the specified `location_id`.
   - **Parameters**:
     - `orderId`: The unique identifier of the order (from URL parameters).
     - `location_id`: The ID of the selected pickup location (from request body).
   - **Validation**:
     - Checks if the specified order exists.
     - Validates that the selected pickup location exists.
   - **Response**:
     - On successful assignment, returns a confirmation message along with the order ID and assigned pickup location ID.
     - Returns appropriate error messages if the order or pickup location is not found.

#### Database Table: `pickup_locations`

The `pickup_locations` table includes the following fields:
- `location_id`: Primary key for identifying the location.
- `name`: Descriptive name of the location.
- `address`: Full address of the pickup point.
- `latitude` and `longitude`: Used for mapping and distance calculations.
- `working_hours`: Operating hours in a readable format, indicating when the location is open.

This feature allows users to select convenient pickup points for their orders, streamlining the logistics process and providing clear information on each location’s availability and working hours.

--- 
