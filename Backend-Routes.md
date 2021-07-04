## Backend Routes
### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
#### `users`
* `GET /api/users` - returns user information for `UserIndex`
    * **Backend** returns abbreviated user information of all users: 
        * **id**, **name**, **profile_url**
* `POST /api/users` - sign up
    * **Frontend** sends:
        * **username**, **email**, **password**, **birthday**
    * **Backend** returns:
        * **current user** information: 
            * **currentuserId**, **username**, **email**, **birthday**, **profile_url**
        * **current user** abbreviated server information: 
            * **server_id**, **name**, **profile_url**
* `PATCH /api/users/:id` - edits user information
    * **Frontend** sends:
        * **username, email, password, birthday**
* `DELETE /api/users/:id` - deletes user
    * **Frontend** sends: 
        * **email, password**

#### `session`
* `POST /api/session` - log in
    * **Frontend** sends: 
        * **email, password**
    * **Backend** returns:
        * current user information: **currentuserId, username, email, birthday, profile_url**
* `DELETE /api/session` - log out

#### `servers`
* `GET /api/servers/:id` - basically show, get one server's information
    * **Frontend** sends: 
        * **server_id** as **:id**, **currentUserId**
    * **Backend** returns:
        * current user information: 
            * **currentuserId, username, email, birthday, profile_url**
* `POST /api/servers` - create server
    * **Frontend** sends: 
        * **name, profile_pic**
    * **Backend** verifies that current_user is founder
* `PATCH /api/servers/:id` - edits server
    * **Frontend** sends: 
        * **name** or **profile_pic**
    * **Backend** verifies that current_user is founder
* `DELETE /api/servers/:id` - deletes server
    * **Backend** verifies that current_user is founder

#### `serverMemberships`
* `POST /api/server_memberships` - subscribe to server
    * **Frontend** sends 
        * **server_id**
    * Backend uses current_user information and sent server information to create membership in table
* `DELETE /api/server_memberships/:id` - unsubscribe to server
    * **Frontend** sends 
        * **server_id**
    * Backend uses current_user information and sent server information to delete membership in table

#### `textChannels`
* `POST /api/text_channels` - create text channel within server
    * **Frontend** sends 
        * **name**
* `PATCH /api/text_channels/:channel_id` - edits text channel within server
    * **Frontend** sends 
        * **name**
* `DELETE /api/text_channels/:channel_id` - deletes text channel within server

#### `privateChannels`
* `GET /api/private_channels/` - gets private channels associated with current user
    * **Frontend** sends 
        * **currentUserId**
    * **Backend** returns abbreviated private channel information:
        * **id, name, profile_url**
* `GET /api/private_channels/:id` - gets info about a specific private channel
    * **Frontend** sends: 
        * **other user id** as **:id**, **currentUserId**
    * **Backend** returns abbreviated private channel information:
        * **id, name, profile_url**
* `PATCH /api/private_channels/:channel_id` - edits private channel
    * **Frontend** also sends:
        * **name**
* Will likely later include PATCH and DELETE (when adding private group functionality)

#### `messages`
* `POST /api/messages` - post text message on channel
    * **Frontend** sends:
        * **body, channel_id**
    * Backend returns: 
        * **body, channel_id, author_id, created_at, and updated_at**
* `PATCH /api/messages/:message_id` - edits text message on text channel
    * **Frontend** also sends: 
        * **body**
    * Backend verifies that current_user is author
* `DELETE /api/messages/:message_id` - deletes text message on text channel
    * Backend verifies that current_user is author