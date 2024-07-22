# User Stories

## Users

### Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

**When I'm on the /signup page**

I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
I would like the website to log me in upon successful completion of the sign-up form.
So that I can seamlessly access the site's functionality.
When I enter invalid data on the sign-up form:

I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

### Log In

As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

**When I'm on the /login page**

I would like to be able to enter my email and password on a clearly laid out form.
I would like the website to log me in upon successful completion of the log-in form.
So that I can seamlessly access the site's functionality.
When I enter invalid data on the log-in form:

I would like the website to inform me of the validations I failed to pass and repopulate the form with my valid entries (except my password).
So that I can try again without needing to refill forms I entered valid data into.

### Demo User

As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

When I'm on either the /signup or /login pages

I can click on a Demo User button to log me in and allow me access as a normal user.
So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

**While on any page of the site**

I can log out of my account and be redirected to a page displaying recent messages.
So that I can easily log out to keep my information secure.
5. Channel Management
As a logged in user, I want to be able to create and manage multiple channels for different topics or groups.

## 1. Server CRUD

### Creating Servers

As a logged-in user, I want to be able to create a new server.

**When I'm on the /new-server page**

I can create a new server by entering a name and description.
So that I can organize conversations by topic or group.

### Viewing Servers

As a logged-in user, I want to be able to see a list of all available servers.

**When I'm on the /servers page**

I can see a list of all available servers.
So that I can select and join the servers I'm interested in.

### Editing Servers

As a logged-in user, I want to be able to edit the details of servers I have created.

**When I'm on the /servers/:id page**

I can edit the name and description of my servers.
So that I can update information as needed.

### Deleting Servers

As a logged-in user, I want to be able to delete servers I have created.

**When I'm on the /servers/:id page**

I can delete my servers.
So that I can remove servers that are no longer needed.

## 2. Channel CRUD

### Creating Channels

### When I'm on the /new-channel page

I can create a new channel by entering a name and description.
So that I can organize conversations by topic or group.
Viewing Channels:

**As a logged in or logged out user**

**When I'm on the /channels page**

I can view a list of available channels.
So that I can select and join the channels I'm interested in.

### Editing Channels

**As a logged in user**
**When I'm on the /channels/:id**
**page**

I can edit the name of channels I have created.
So that I can update information as needed.

### Deleting Channels

**As a logged in user**
**When I'm on the /channels/:id**
**page**

I can delete channels I have created.
So that I can remove channels that are no longer needed.

## 3. Real-time Messaging CRUD

As a logged in user, I want to be able to send and receive messages in real-time within a channel.

I can type and send messages that will instantly appear in the chat.
I can see messages from other users appear in real-time.
So that I can have live conversations with other users.

### Creating Messages

I can type and send messages that will instantly appear in the chat.
Other users in the channel can see my messages appear in real-time.
Example:
I type a message in the input box and press enter or click the send button.
The message is displayed in the chat window immediately, and other users in the channel can see it without needing to refresh their page.

### Reading Messages

**When I'm on the /channels/:id page**

I can see messages from other users appear in real-time.
I can scroll through previous messages in the channel to read past conversations.
Example:
I join a channel and immediately see the latest messages that have been sent.
As new messages come in, they appear at the bottom of the chat window, and I can scroll up to read older messages.

### Updating Messages

**When I'm on the /channels/:id page**

I can edit my previously sent messages.
Other users in the channel will see the updated message in real-time.
Example:
I click the "Edit" button next to my message.
I update the text and save the changes.
The updated message is displayed in the chat window, with an indication that it has been edited, and other users see the updated message immediately.

### Deleting Messages

**When I'm on the /channels/:id page**

I can delete my previously sent messages.
Other users in the channel will see that the message has been deleted in real-time.
Example:
I click the "Delete" button next to my message.
The message is removed from the chat window, and other users see that the message has been deleted, often with a placeholder indicating that a message was removed.

## 4. Server Membership

As a logged-in user, I want to be able to join and leave servers.

**When I'm on the /servers page**

I can join a server by clicking a join button.
I can leave a server by clicking a leave button.
So that I can manage my server memberships.

 


## Bonus 

### Adding Reactions

As a user, I want to be able to add reactions to messages to express my feelings or thoughts about the message.

### Adding Reactions to Messages

****When I'm viewing a message****

I can add a reaction to the message by clicking on a reaction icon.
So that I can express my feelings or thoughts without typing a message.

**Viewing Reactions on Messages**

When I'm viewing a message with reactions

I can see the reactions that have been added to the message.
So that I can understand the sentiments of other users towards the message.

**Removing Reactions from Messages**

As a logged-in user

I can remove a reaction that I previously added to a message.
So that I can change my expression if my feelings or thoughts change.

**Viewing Reactions Summary**

When I'm viewing a message with multiple reactions

I can see a summary of all the reactions on the message.
So that I can quickly understand the overall sentiment of other users towards the message.



### User Profiles CRUD

As a user, I want to have a profile that displays my status, avatar, and other personalized information.

## Viewing Profiles

**When I'm on the /profile page**

I can view my profile information and update my status.
So that I can personalize my user experience.

## Editing Profiles

As a logged in user

I can update my avatar, status, and other profile details.
So that I can keep my profile information current and accurate.
8. Notifications and Alerts
As a user, I want to receive real-time notifications about new messages, mentions, and updates.

## When I receive a new message or mention

I will get a notification alert.
So that I stay informed about important interactions in the platform.
