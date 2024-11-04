
### createBooking

The `createBooking` function is responsible for efficiently handling new bookings with multiple checks, validations, and processes to ensure that each booking follows the system’s rules and provides a seamless user experience. Here is a breakdown of each major component:

1. **Data Validations**:
   - The function first checks for all required fields, including the rental type (e.g., "hourly" or "daily") and the `start_date` and `end_date`.
   - It ensures that the rental type is valid by checking if it matches either "hourly" or "daily." This helps prevent incorrect data entry and ensures that only supported rental types are used.

2. **Availability Check**:
   - After validating input data, the function checks if the requested item is available within the specified time frame by scanning existing bookings for conflicts.
   - If there are any overlapping bookings, the system returns an error message, notifying the user that the item is unavailable for the selected dates.

3. **Pricing Calculation**:
   - The function calculates the total price based on the rental duration, using either hourly or daily rates as defined in the pricing rules.
   - It also adds platform fees to the final cost, ensuring all necessary charges are included. This total price is then recorded as part of the booking information.

4. **Discount Application**:
   - The system applies any applicable discounts, which may include user-specific or item-specific discounts, reducing the total price based on these criteria.
   - These discounts are retrieved from the pricing rules or user profile settings, creating a customized price based on the user's relationship with the platform.

5. **User Points Update**:
   - Once the booking is confirmed, the system updates the user’s points based on the rental duration, incentivizing frequent rentals.
   - This transaction is recorded in the user’s points history, providing a transparent record for users to track their points accumulation over time.

6. **Insurance Record**:
   - For added security, the function either retrieves existing insurance details linked to the booking or inserts a new insurance record.
   - This ensures that the item is covered for the rental period, providing protection for both the user and the owner.

7. **User Category Orders**:
   - To enhance user profiles, the function updates the user’s order count in the category associated with the item being rented. This allows the platform to track users’ activity across different item categories and adjust offers accordingly.

### Core Booking Management Functions

In addition to the `createBooking` function, there are several essential functions that manage key booking operations. These functions form the backbone of the booking management system, ensuring that users, owners, and admins have full control over booking activities.

#### 1. `getBookings`
   - This function retrieves booking records based on the user's role and permissions:
     - **User**: Can view only their bookings.
     - **Owner**: Can view bookings specifically for items they own.
     - **Admin**: Has access to view all bookings across the platform.
   - The function queries the database and applies filters according to the role of the requesting user, then returns a structured list of relevant bookings.

#### 2. `updateBooking`
   - The `updateBooking` function allows users to modify existing booking details, such as the `end_date` of the rental period.
   - It verifies the booking ownership by matching the booking with the requesting user.
   - Once validated, the function recalculates the total price based on the new dates and updates the record in the database, ensuring the booking information stays accurate.

#### 3. `deleteBooking`
   - This function enables users to cancel a booking, making the rental dates available to others.
   - It first confirms that the booking belongs to the user requesting deletion.
   - Once confirmed, the function deletes the booking record from the database and sends a success message, completing the cancellation process.

---

### Notification System

Each of these core booking actions can trigger notifications for improved communication. For example, when a new booking is created, a notification is sent to the item owner, detailing the booking information. This is managed through a `sendNotification` function that logs messages in the `notifications` table, including fields like `user_id`, `booking_id`, message content, and a timestamp.

