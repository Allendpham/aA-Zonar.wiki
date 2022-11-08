# User-facing routes

## `/login`

### Log in page


This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /register`
* `POST /register`

## /@me

This page displays all of the servers and direct messages that the logged in user is a member of as well as navigation buttons to edit user account.

* `GET /@me`

## /servers/:serverId

This page displays the specified server and its channels.
* `GET /server/:serverId`

## /servers/:serverId/channels/:channelId

This page displays a text channel within a specific server

* `GET /server/:serverId/channels/:channelId`

## /@me/:private_chatid

This page displays the details and messages for a specific private chat.

* `GET /@me/:private_chatId`