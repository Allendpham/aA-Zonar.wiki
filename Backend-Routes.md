# API routes
##`/session`
* A registered user may log in with valid credentials or logout
   * `GET /session`
   * `POST /session`
   * `DELETE /session`

##`/users`
* A user can create an account.
   * `POST /users`
* A logged in user can view a user profile
   * `GET /users/:userId`
* A logged in user can delete their account
   * `DELETE /users/:userId`
* A logged in user can update their account
   * `UPDATE /users/:userID`


## /servers/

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
   * `GET /servers/:serverId/channels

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

## `/messages`

* Allow a user to get o

## /@me/:private_chatid

This page displays the details and messages for a specific private chat.

* `GET /@me/:private_chatId`