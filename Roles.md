### Admin

**(controllers/userController.js)**
- **addUser**
  - Adds a new user to the system.
  - Validates input data and requires admin authorization.
  - Encrypts password using bcrypt before saving.

- **getAllUsers**
  - Retrieves all users in the database.
  - Restricted to admin view only.

- **deleteUser**
  - Deletes a user from the system.
  - Requires admin authorization and validates user existence.

- **updateUser**
  - Updates a user’s information.
  - Allows only admins to perform this action, encrypting password if changed.

- **getUserRolePercentages**
  - Retrieves distribution statistics for user roles (Admin, Owner, User, Delivery).
  - Restricted to admin view for platform user analysis.

**(controllers/itemController.js)**
- **createItem**
  - Allows admins to create items, associating them with specified owner’s username.

- **getAllItems**
  - Enables admins to view all items in the system.

- **getItemById**
  - Grants admins access to any item by ID.

- **updateItem**
  - Admins can modify any item’s details and save changes to the database.

- **deleteItem**
  - Permits admins to delete any item after ownership validation.

- **filterItems**
  - Admins can filter and access items based on various criteria.

**(controllers/statisticsController.js)**
- **getRevenueStatistics**
  - Provides overall revenue statistics including bookings and platform fees for admin analysis.

- **getDailyRevenue**
  - Shows daily breakdowns of bookings, revenue, and fees for trend analysis.

**(controllers/discountLevelController.js)**
- **getAllDiscountLevels**
  - Retrieves all discount levels, restricted to admin view.

- **getDiscountLevelById**
  - Allows admins to view specific discount levels.

- **createDiscountLevel**
  - Enables admins to set discount levels based on point thresholds.

- **updateDiscountLevel**
  - Admins can update point thresholds and percentages for discounts.

- **deleteDiscountLevel**
  - Grants admins the ability to remove discount levels from the system.

**(controllers/userPointsHistoryController.js)**
- **getAllUserPointsHistory**
  - Allows admins to view the entire user points history.

- **addUserPointsHistory**
  - Enables admins to add records for rewards given to users.

- **updateUserPointsHistory**
  - Grants admins control to update points history entries.

- **deleteUserPointsHistory**
  - Permits admins to delete any points history entry.

 **(controllers/reviewsController.js)**

- **getAllRating**
  - View all reviews across the platform.

- **admindeleteRating**
  - Delete any review after validating its existence.

- **getRatingsByItemId**
  - View all ratings associated with a specific item.

**(controllers/insuranceController.js)**

- **getAllInsurance**
  - View all insurance records across the platform.

- **deleteInsuranceById**
  - Delete any insurance record by ID after validation.

- **getInsuranceByUserId**
  - View insurance records associated with a specific user ID.

**(controllers/discountController.js)**

- **addDiscount**  
  - Allows admins to add a new discount to a specified item in the system.

- **getDiscounts**  
  - Admins can retrieve all discounts associated with a specific item.

**(controllers/notificationsController.js)**

- **getAllNotifications**  
   - Allows the admin to view all notifications for a specific user based on `notificationId`, including notifications related to bookings between users and owners.

- **getNotificationByIdHandler**  
    - Grants the admin access to view the details of a specific notification by `notificationId`, whether it's related to any user or owner.

**(controllers/pricingRulesController.js)**

- **getAllPricingRules**  
   - Allows the admin to view all pricing rules across the platform, including rules set by different owners for their items.

- **getPricingRuleById**  
   - Grants the admin access to view detailed information of a specific pricing rule by pricingRuleId, regardless of which owner created it.

- **createPricingRule**  
   - Admin has the permission to create new pricing rules if needed. This can include setting global rules applicable for special cases or seasons.

- **updatePricingRule**  
   - Admin can update any existing pricing rule, including those set by individual owners, for oversight and standardization purposes.

- **deletePricingRule**  
   - Admin has permission to delete any pricing rule as necessary, ensuring compliance with platform-wide policies.
**(controllers/seasonController.js)**

- **createSeason**
  - Allows the admin to add a new season to the system.
  - Requires admin authorization and validates input data to ensure all necessary season information is provided.

- **getAllSeasons**
  - Retrieves a list of all seasons stored in the database.
  - Accessible only to the admin to manage and review all season data.

- **updateSeason**
  - Updates specific details of an existing season, such as start and end dates.
  - Requires admin authorization and checks that the season exists before applying updates to prevent errors.

- **deleteSeason**
  - Removes a season from the database based on its ID.
  - Requires admin authorization and verifies the season’s existence before deletion to ensure data integrity.

**(controllers/logisticsController.js)**

- **createLogistics**
  - Allows Admin to create new logistics records for any user.
  - Requires details like `pickupLocation`, `deliveryAddress`, and `deliveryOption`.
  - Calculates the delivery price based on the distance between pickup and delivery locations.
  
- **getLogistics**
  - Retrieves all logistics entries in the system.
  - Accessible only by Admin to view the full logistics history.

- **getLogisticsById**
  - Allows Admin to view a specific logistics entry by ID.

- **updateLogistics**
  - Admin can modify logistics details, including pickup location, delivery address, delivery option, and status.
  - If the status changes to "in_progress," a notification is sent to the user.

- **deleteLogistics**
  - Allows Admin to delete any logistics record by ID.

- **getNearbyLocations**
  - Admin can retrieve nearby logistics locations based on latitude and longitude coordinates.

- **getLogisticsByUser**
  - Retrieves all logistics entries associated with a specific user.

- **getLogisticsByStatus**
  - Filters logistics entries by status (e.g., pending, in_progress, completed) for review and management.

- **processPayment**
  - Admin can process logistics payments for a specific logistics entry.
  - Supports Visa and cash payments, with notifications for successful Visa payments.

---

### User

**(controllers/userController.js)**
- **getOwnProfile**
  - Retrieves the profile of the logged-in user, restricted to user access.

- **updateOwnProfile**
  - Allows users to update their profile, encrypting password if changed.

- **deleteOwnAccount**
  - Allows users to delete their account, removing data from the database.

- **searchUser**
  - Searches users by username or role, providing filtered results.

**(controllers/itemController.js)**
- **getAllItems**
  - Provides users access to all items without restriction.

- **getItemById**
  - Allows users to view item details by ID.

- **filterItems**
  - Enables users to search and filter items based on criteria.

 **(controllers/reviewsController.js)**

- **createRating**
  - Submit a rating for an item they’ve used.

- **deleteRating**
  - Delete their own reviews, restricted by user ownership of the review.

- **updateReview**
  - Modify their own reviews, ensuring only the creator can update.

- **getRatingsByItemId**
  - View reviews for a specific item.

**(controllers/logisticsController.js)**

- **createLogistics**
  - Users can create a logistics entry for their own orders.
  - Requires `pickupLocation`, `deliveryAddress`, and `deliveryOption`.
  - Delivery price is calculated based on distance.

- **getLogistics**
  - Users can view their own logistics entries.

- **getLogisticsById**
  - Retrieves specific logistics details by ID, limited to the user's own entries.

- **getLogisticsByUser**
  - Allows users to retrieve all logistics entries associated with their account.

- **processPayment**
  - Users can make payments for their logistics entries using Visa or cash.
---

### Owner

**(controllers/itemController.js)**
- **createItem**
  - Allows owners to create items associated with their username.

- **getItemById**
  - Retrieves specific items owned by the requester.

- **updateItem**
  - Updates details of items owned by the requester, saving changes.

- **deleteItem**
  - Allows owners to delete items they own.

- **filterItems**
  - Provides filtering options to view specific items owned by the requester.

 **(controllers/reviewsController.js)**

- **getRatingsByItemId**
  - View ratings for items they own.

**(controllers/discountController.js)**

- **addDiscount**  
  - Allows Owners to add a new discount to their own items in the system.

- **getDiscounts**  
  - Owners can access discounts that apply to their own items.

**(controllers/notificationsController.js)**

- **getAllNotifications**  
  - Allows the owner to view all notifications related to their items, such as booking notifications made by users. The owner can see all notifications linked to their items.

- **getNotificationByIdHandler**  
  - Allows the owner to access the details of a specific notification by `notificationId`, enabling them to view booking details related to their items by users (such as the username of the booking user and booking date).

**(controllers/pricingRulesController.js)**

- **getAllPricingRules**  
  - Allows the owner to view all pricing rules they have created for their items, giving them control over pricing models for their listings.

- **getPricingRuleById**  
   - Allows the owner to view the details of a specific pricing rule by pricingRuleId, as long as it pertains to their own items.

- **createPricingRule**  
   - Owners have permission to create pricing rules specific to their items. This enables them to define item-specific pricing models, such as daily, hourly rates, or discounts based on rental duration.

- **updatePricingRule**  
   - Owners can update their own pricing rules, giving them the flexibility to adjust pricing based on market conditions or specific requirements.

- **deletePricingRule**  
   - Allows the owner to delete any pricing rules they have created if the rules are no longer applicable to their items.

### Delivery

**(controllers/logisticsController.js)**

- **createLogistics**
  - Allows Delivery personnel to create logistics records.
  - Requires `pickupLocation`, `deliveryAddress`, and `deliveryOption`.
  
- **getLogistics**
  - Delivery personnel can view all logistics entries they have access to.

- **getLogisticsById**
  - Retrieves specific logistics entries by ID.

- **updateLogistics**
  - Delivery personnel can update logistics entries assigned to them, including details like pickup and delivery options.
  - If the status changes to "in_progress," a notification is sent to the user.

- **deleteLogistics**
  - Allows Delivery personnel to delete logistics entries they manage.

- **getNearbyLocations**
  - Delivery personnel can retrieve nearby logistics options to optimize delivery routes.

- **getLogisticsByUser**
  - Allows Delivery personnel to access logistics entries by user, limited to users within their area of responsibility.

- **getLogisticsByStatus**
  - Filters logistics entries by status for Delivery personnel to prioritize tasks (e.g., pending deliveries).

- **processPayment**
  - Allows Delivery personnel to manage payments for logistics services they provide.



