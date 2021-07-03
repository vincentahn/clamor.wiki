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
    * Backend verifies that current_user is founder
* `PATCH /api/servers/:id` - edits server
    * Frontend sends name or profile_pic
    * Backend verifies that current_user is founder
* `DELETE /api/servers/:id` - deletes server
    * Backend verifies that current_user is founder

#### `serverMemberships`
* `POST /api/server_memberships` - subscribe to server
    * Frontend sends server_id
    * Backend uses current_user information and sent server information to create membership in table
* `DELETE /api/server_memberships/:id` - unsubscribe to server
    * Frontend sends server_id
    * Backend uses current_user information and sent server information to delete membership in table

#### `textChannels`
* `POST /api/text_channels` - create text channel within server
    * Frontend sends name
* `PATCH /api/text_channels/:channel_id` - edits text channel within server
    * Frontend sends name
* `DELETE /api/text_channels/:channel_id` - deletes text channel within server

#### `privateChannels`
* `PATCH /api/private_channels/:channel_id` - edits private channel
    * Frontend sends name
* Will likely later include PATCH and DELETE (when adding private group functionality)

#### `messages`
* `POST /api/messages` - post text message on text channel
    * Frontend sends body
    * Backend saves author_id, created_at, and updated_at
* `PATCH /api/messages/:message_id` - edits text message on text channel
    * Frontend sends body
    * Backend verifies that current_user is author
* `DELETE /api/messages/:message_id` - deletes text message on text channel
    * Backend verifies that current_user is author