### Collaborative Messaging API

The Collaborative Messaging API facilitates secure, role-based communication within the system, allowing specific interactions between defined user roles. This API enforces privacy by restricting message exchanges to approved role pairs, ensuring admins cannot access user messages.

---

#### Functionality

1. **Send Message**
   - **Description:**  
      Enables a user to send a message to another user within allowed roles (User-Owner or User-Delivery).
   - **Authorization:**  
      Requires JWT authentication with permitted roles: `['user', 'owner', 'delivery']`. Messages cannot be exchanged between other role combinations.
   - **Parameters:**
     - `receiverUsername`: Username of the message recipient.
     - `message`: Content of the message.
     - `receiverRole`: Role of the recipient.
   - **Response:**  
      Returns a confirmation message on successful delivery.

---

2. **Fetch Messages**
   - **Description:**  
      Retrieves all messages between two users who have permitted roles, providing chat history only for allowed role pairs.
   - **Authorization:**  
      JWT authentication required for roles: `['user', 'owner', 'delivery']`. Access is limited to messages between User-Owner and User-Delivery pairs, with admins restricted from viewing.
   - **Parameters:**
     - `receiverUsername`: Username of the recipient.
   - **Response:**  
      Returns an array containing all messages exchanged between the specified users.

---

3. **Send Reply to Message**
   - **Description:**  
      Allows users to reply to a specific message in an ongoing conversation, supporting threaded discussions.
   - **Authorization:**  
      JWT authentication required with roles: `['user', 'owner', 'delivery']`. Replies are only permitted in User-Owner or User-Delivery conversations.
   - **Parameters:**
     - `senderUsername`: Username of the message sender.
     - `receiverUsername`: Username of the recipient.
     - `message`: Content of the reply.
     - `replyToMessageId`: ID of the message being replied to.
   - **Response:**  
      Returns a confirmation message on successful reply submission.

---

#### Routes

- **POST** `/api/messages/send`: Sends a new message between allowed role pairs.
- **GET** `/api/messages/:receiverUsername`: Retrieves messages between the authenticated user and specified recipient.
- **POST** `/api/messages/sendReply`: Sends a reply to an existing message within a conversation thread.

---

#### Restrictions and Role Permissions

- **Allowed Message Exchanges:**
  - User ↔ Owner
  - User ↔ Delivery
- **Restricted Access:**
  - Admins are prohibited from accessing messages exchanged between users, ensuring privacy.

This API enforces role-based permissions to secure communications, allowing only authorized users to interact with relevant counterparts and protecting sensitive messages from unauthorized access.