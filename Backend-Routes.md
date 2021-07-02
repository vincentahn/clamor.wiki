## Backend Routes
### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
#### `users`
* `GET /api/users` - returns user information for `UserIndex`
    * Retrieves users, servers, text_channels, messages, private_channels, and session.current_user information to save in store state
* `POST /api/users` - sign up
    * Frontend sends username, email, password and birthday
* `PATCH /api/users/:id` - edits user information
    * Frontend sends username, email, password, and birthday
* `DELETE /api/users/:id` - deletes user
    * Frontend sends email and password

#### `session`
* `POST /api/session` - log in
    * Sends email and password
* `DELETE /api/session` - log out

#### `servers`
* `POST /api/servers` - create server
    * Frontend sends name and profile_pic

* `PATCH /api/servers/:id` - edits server
* `DELETE /api/servers/:id` - deletes server

#### `textChannels`
* `GET /api/text_channels` - returns text channels information for `ChannelIndex`
* `POST /api/text_channels` - create text channel within server
* `PATCH /api/text_channels/:channel_id` - edits text channel within server
* `DELETE /api/text_channels/:channel_id` - deletes text channel within server

#### `textMessages`
* `GET /api/text_messages` - returns text channel's message information for `MessageIndex`
* `POST /api/text_messages` - post text message on text channel
* `PATCH /api/text_messages/:message_id` - edits text message on text channel
* `DELETE /api/text_messages/:message_id` - deletes text message on text channel

#### `privateChannels`
* `GET /api/private_channels` - receives user and other user id to access private channel
* `PATCH /api/private_channels/:channel_id` - edits private channel

#### `privateMessages`
* `GET /api/private_messages` - returns private channel's message information for `MessageIndex`
* `POST /api/private_messages` - post private message
* `PATCH /api/private_messages/:message_id` - edits private message
* `DELETE /api/private_messages/:message_id` - deletes private message