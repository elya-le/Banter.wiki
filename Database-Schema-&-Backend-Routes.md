# Database Schema
<img width="500" alt="V2-Banter-Schema" src="https://github.com/elya-le/Banter/assets/31877576/2d7fe4ba-0406-4c26-aba0-96a04fb57a05">



# Backend Routes

### Users

GET /api/users/
* Returns the information for all users
GET /api/users/:id
* Returns the information for one user

### Sessions

GET /api/auth/
* Returns the information for the logged in user
POST /api/auth/signup
* Signs a new user up
POST /api/auth/login
* Logs in a user
DELETE /api/auth/
* Logs out a user

### Channels

GET /api/channels/
* Returns the information for all channels
POST /api/channels/
* Creates a new channel
GET /api/channels/:id
* Returns the information for one channel
PUT /api/channels/:id
* Edits the information for one channel
DELETE /api/channels/:id
* Deletes a channel

### Messages

GET /api/messages/
* Returns the information for all messages
POST /api/messages/
* Creates a new message
GET /api/messages/:id
* Returns the information for one message
PUT /api/messages/:id
* Edits the information for one message
DELETE /api/messages/:id
* Deletes a message

### Reactions

POST /api/messages/:id/reactions/
* Adds a reaction to a message.
DELETE /api/reactions/:id
* Removes a reaction from a message.

### Friends

POST /api/friends/
* Sends a friend request
GET /api/friends/
* Returns the list of friends and pending requests
PUT /api/friends/:id
* Accepts or declines a friend request
DELETE /api/friends/:id
* Removes a friend

### User Profiles

GET /api/profile/:id
* Returns the profile information for one user.
PUT /api/profile/:id
* Updates the profile information for one user.
DELETE /api/profile/:id
* Deletes a user account and associated data.

