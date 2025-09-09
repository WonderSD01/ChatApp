# Data Model and Security Rules Explanation

## Data Model

### Users Collection
- **Document ID**: User UID (from Firebase Auth)
- **Fields**:
  - `displayName` (string): User's display name
  - `email` (string): User's email address
  - `online` (boolean): Current online status
  - `lastSeen` (timestamp): Last seen timestamp
  - `typingInRoom` (string, optional): Room ID where user is typing

### Rooms Collection
- **Document ID**: Auto-generated
- **Fields**:
  - `members` (array of strings): Array of user UIDs in the room
  - `createdAt` (timestamp): Room creation timestamp

### Messages Subcollection (under Rooms)
- **Document ID**: Auto-generated
- **Fields**:
  - `senderId` (string): UID of message sender
  - `text` (string): Message content
  - `timestamp` (timestamp): Message timestamp
  - `type` (string): Message type (currently "text")

## Security Rules Explanation

### Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own document
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Rooms: Users can read/write if they are members
    match /rooms/{roomId} {
      allow read, write: if request.auth != null &&
        request.auth.uid in resource.data.members;
      allow create: if request.auth != null &&
        request.auth.uid in request.resource.data.members;

      // Messages: Only room members can read/write
      match /messages/{messageId} {
        allow read, write: if request.auth != null &&
          request.auth.uid in get(/databases/$(database)/documents/rooms/$(roomId)).data.members;
      }
    }
  }
}
```

### Why These Rules?

1. **Users Collection**: Users can only access their own profile data to maintain privacy.

2. **Rooms Collection**: 
   - Read/Write: Only members of the room can access it
   - Create: Users can create rooms if they are listed as members

3. **Messages Subcollection**: 
   - Only room members can read/write messages
   - Uses `get()` to fetch room data and check membership

### Security Benefits

- **Privacy**: Users can't see other users' private data
- **Access Control**: Only chat participants can view messages
- **Data Integrity**: Prevents unauthorized room creation or message posting
- **Authentication Required**: All operations require valid Firebase Auth token

This ensures that chat conversations remain private between the intended participants only.
