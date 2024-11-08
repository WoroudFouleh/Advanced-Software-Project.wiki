### **Cron Library for Scheduled Jobs**

**Overview:**
The `cron` library allows scheduling tasks to run at specific intervals. In this case, it is used to perform automated background tasks such as updating item statuses and deleting expired bookings in a database.

**Functionality:**
1. **Updating Item Status:**  
   The job updates the status of items to "available" if their related bookings have expired. This ensures that items are marked as available again for new bookings once their previous rental period has ended.

2. **Deleting Expired Bookings:**  
   The job deletes bookings from the database where the `end_date` is earlier than the current time. This helps to keep the bookings table clean and removes records that are no longer needed.

**Schedule:**
- The cron job is scheduled to run every minute, making it frequent enough to ensure that expired bookings are handled and item statuses are updated promptly.

**Benefits:**
- **Automation:** These tasks are automated, reducing the need for manual intervention and ensuring consistent data management.
- **Efficiency:** By automatically cleaning up expired data, the system ensures that only valid records are maintained, which helps with performance and accuracy.
- **Background Processing:** The tasks run in the background without user intervention, improving the overall user experience and system performance.

**Use Cases:**
- **Item Availability Management:** Automatically updating the availability of items after their rental period has expired.
- **Booking Cleanup:** Periodically removing expired bookings from the system to keep the database organized.
