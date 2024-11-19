# Database Design and Integration

The UniVerse application uses **Firebase Firestore** as its primary database, leveraging a NoSQL structure for flexibility and scalability. Below is an enhanced view of the database design.

---

## 4.2 Database Schema Collections Table


### **UserProfile**
| Field         | Data Type      | Description                                           |
|---------------|----------------|-------------------------------------------------------|
| `userId`      | String         | Unique identifier for the user                       |
| `username`    | String         | The display name of the user                         |
| `email`       | String         | Email address for login                              |
| `passwordHash`| String         | Hashed password for authentication                   |
| `bio`         | String         | Short description of the user                        |
| `dateOfBirth` | Date           | User’s birth date in `dd/mm/yyyy` format             |
| `province`    | String         | The province or state where the user resides         |
| `university`  | String         | User’s university                                    |
| `interests`   | List<String>   | List of user-selected interests                      |

---

### **Contacts (Subcollection of UserProfile)**
| Field           | Data Type  | Description                                            |
|------------------|------------|--------------------------------------------------------|
| `contactUserId`  | String     | Unique ID of the connected user                       |
| `username`       | String     | The contact's display name                            |
| `university`     | String     | The contact's affiliated university                   |

---

### **Chats**
| Field        | Data Type      | Description                                           |
|--------------|----------------|-------------------------------------------------------|
| `chatId`     | String         | Unique identifier for each chat                      |
| `messages`   | Subcollection  | Subcollection containing chat messages               |

---

### **Messages (Subcollection of Chats)**
| Field         | Data Type      | Description                                           |
|---------------|----------------|-------------------------------------------------------|
| `messageId`   | String         | Unique ID for each message                           |
| `content`     | String         | The text of the chat message                         |
| `senderId`    | String         | The ID of the message sender                         |
| `timestamp`   | Timestamp      | Time when the message was sent                       |

---

## Data Flow Diagram UniVerse
Below is a diagram illustrating the relationships between the primary collections and their sub-collections in UniVerse:

![IMG_9135](https://github.com/user-attachments/assets/1f32912c-6213-427e-8bde-b96ba74d30d0)


