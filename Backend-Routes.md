# API routes
##`/session`
* A registered user may log in with valid credentials
   * `POST /session/login`

## `/signup`

### Sign up page

* `POST /register`

## /servers/:serverId

This page displays the specified server and its channels.
* `GET /server/:serverId`

## /servers/:serverId/channels/:channelId

This page displays a text channel within a specific server

* `GET /server/:serverId/channels/:channelId`

## /@me/:private_chatid

This page displays the details and messages for a specific private chat.

* `GET /@me/:private_chatId`