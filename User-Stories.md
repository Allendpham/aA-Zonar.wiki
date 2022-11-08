# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Servers

### Create a Server

* As a logged in user, I want to be able to create servers.
  * When I'm on the `/@me` page:
    * I can create a new server with a name and picture.
      * So that I can share my thoughts and memes with my friends.

### Viewing Servers

* As a logged in user, I want to be able to view a selection of the servers I am a member of.
  * When I'm on the `/@me` page:
    * I can view all the servers that I am a member of.
      * So that I can read and interact with the thoughts and memes of my friends through mutual channels.
    * I can also view all of the private servers I am interacting with
      * So that I can read and message between other users

* As a logged in user, I want to be able to view a specific server and its associated channels.
  * When I'm on the `/servers/:serverId` page:
    * I can view the content of a server, as well as the associated channels.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the specified 
        channel.

### Updating Server

* As a logged in user, I can update a server's name and picture that I am an owner of.
  * When I'm on the `/@me` or `/servers/:serverId` page:
    * I can click "Edit" to make changes to the server.
      * So that I can fix any errors I make in my server.

### Deleting Server

* As a logged in user, I want to be able to delete my server by clicking a Delete button associated with the server.
  * When I'm on the `/@me`, `/servers/:serverId` pages:
    * I can click "Delete" to permanently delete a server I have created.

## Channels

### Create a Text Channel

* As a logged in user and an admin of a server, I want to be able to create a text channel.
  * When I'm on the `/servers/:serverId/channels` page:
    * I can create a new text channel with a name.
      * So that I can share my thoughts and memes with my friends.

### Viewing a Text Channel

* As a logged in user, I want to be able to view a selection of the channels in a server I am a member of.
  * When I'm on the `/servers/:serverId` page:
    * I can view all the channels of a server I am a member of.
      * So that I can read and interact with the thoughts and memes of my friends through mutual channels.

* As a logged in user, I want to be able to view a specific channel and its associated messages.
  * When I'm on the `/servers/:serverId/channels/:channelId` page:
    * I can view the content of a channel, as well as the associated messages.
      * So that I can read and interact with the thoughts and memes of my friends, and add my own thoughts and memes in the specified 
        channel.

### Updating a Text Channel

* As a logged in user, I can update a channel's name.
  * When I'm on the `/servers/:serverId` or `/servers/:serverId/channels` page:
    * I can click "Edit" to make changes to the text channel.
      * So that I can rename the channel.

### Deleting a Text Channel

* As a logged in user, I want to be able to delete my text channel by clicking a Delete button associated with the text channel.
  * When I'm on the `/servers/:serverId`, `/servers/:serverId/channels` pages:
    * I can click "Delete" to permanently delete a text channel I have created.

## Private Chat

### Create a Private Chat

* As a logged in user, I want to be able to create a private chat to interact with other users directly.
  * When I'm on the `/@me` page:
    * I can create a new private chat with another user or a name for a group of users.
      * So that I can share my thoughts and memes with my close friends.

### Viewing a Private Chat

* As a logged in user, I want to be able to view a selection of the private chats with users I am interacting with.
  * When I'm on the `/@me` page:
    * I can view all the private chats with users I am interacting with.
      * So that I can read and interact with the thoughts and memes of my close friends through private messages.

* As a logged in user, I want to be able to view a specific server and its associated channels.
  * When I'm on the `/@me/:private_chat_id` page:
    * I can view the content of a private chat
      * So that I can read and interact with the thoughts and memes of my close friends, and add my own thoughts and memes in the specified 
        chat.

### Updating a Private Chat 

* As a logged in user, I can update a private chat's name and picture if I am a member of this private chat.
  * When I'm on the `/@me` or `/@me/:private_chat_id` page:
    * I can edit the title of the group chat that I am a member of

### Deleting a Private Chat

* As a logged in user, I want to be able to delete my group's private chat by clicking a Delete button associated with the group's private chat.
  * When I'm on the `/@me`, `/servers/:serverId` pages:
    * I can click "Delete" to leave a private chat with a group that I am a part of.
      * If all members leave the group, the group private chat is permanently deleted.