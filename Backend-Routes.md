# API routes
## `/session`
* A registered user may log in with valid credentials or logout
   * `GET /session`
   * `POST /session`
   * `DELETE /session`

## `/users`
* A user can create an account.
   * `POST /users`
* A logged in user can view a user profile
   * `GET /users/:userId`
* A logged in user can delete their account
   * `DELETE /users/:userId`
* A logged in user can update their account
   * `UPDATE /users/:userID`


## `/servers/`

* Allows a user to view all servers or a specific server they are a member of
   * `GET /servers`
   * `GET /servers/:severId`

* Allows a user to create a server
   * `POST /servers`

* Allow a user to delete a server they own
   * `DELETE /servers/:serverId`

* Allow a user to update information about a server they own
   * `UPDATE /servers/:serverId`

## `servers/:serverId/channels/`

* Allow a user to view all text channels belonging to a specific server
   * `GET /servers/:serverId/channels`

## `/servers/:serverId/channels/:channelId`

* Allow a user to create a channel on a server they are an admin of
   * `POST /servers/:serverID/channels`

## `/channels`

* Allow a user to view the details of a specific channel
   * `GET /channels/:channelId`

* Allow a user to update details of a specific channel on a server they are an admin of
   * `UPDATE /channels/:channelId`

* Allow a user to delete a specific channel on a server they are an admin of
   * `DELETE /channels/:channelId`

* Allow a user to view all messages in a channel
   * `GET /channels/:channelId/messages`

* Allow a user to post messages in a channel
   * `POST /channels/:channelId/messages`

## `/private_chat`
* Allow a user to view a list of all chats they are a part of
   * `GET /private_chat/current

* Allow a user to view the details of a specific chat
   * `GET /private_chat/:chatId`

* Allow a user to update details of a specific chat they are a part of
   * `UPDATE /private_chat/:chatlId`

* Allow a user to leave a specific chat
   * `DELETE /private_chat/:chatlId`

* Allow a user to view all messages in a channel
   * `GET /private_chat/:chatlId/messages`

* Allow a user to post messages in a channel
   * `POST /private_chat/:chatlId/messages`



## `/channel_messages/`

* Allow a user to delete a specific message they created or in a server they are an admin of
   * `DELETE /channel_messages/:channel_message_id`

* Allow a user to edit a specific message they created
   * `UPDATE /channel_messages/:channel_message_id`

## `/private_chat_messages/`

* Allow a user to delete a specific message they created in a private chat
   * `DELETE /private_chat_messages/:channel_message_id`

* Allow a user to edit a specific message they created in a private chat
   * `UPDATE /private_chat_messages/:channel_message_id`