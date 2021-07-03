## Frontend Routes
* `/`
    * `Splash` - Just Splash page to look pretty and lead in to `/login` or `/channels/@me`
        * If logged in a button will say "Open Discord", otherwise it will say "Log In"
* `/login`
    * `LoginForm` - Can call `POST /api/session` or move to `/signup`
* `/signup`
    * `SignupForm` - Can call `POST /api/users` or move to `/login`
* `/channels/@me`
    * `Main` - Consolidates other components, calls `GET /api/users` with mount
        * `ServerIndex` - On left hand side of screen, shows all servers user is involved with
            * `ServerIndexItem` - Circles inside `ServerIndex` that show server pic and represent links to `/channels/:serverId`
            * `ServerForm` - Modal accessed through one of the links inside `ServerIndex`. Can call `POST /api/servers`
        * `ChannelIndex` - Right of `ServerIndex` and above `CurrentUserOptions`, displays "Users" option and private channel servers user is involved with
            * `ChannelIndexItem` - Links inside `ChannelIndex` that show channel pic and represent links to `channels`@me`
        * `CurrentUserOptions` - Below `ChannelIndex`, a small component displaying current user profile pic and leading towards `CurrentUserForm`
            * `CurrentUserForm` - Overlay that leads to options like Log Out button (calls `DELETE /api/session`), changing user information (calls `PATCH /api/users/:id`), and deleting account (calls `DELETE /api/users/:id`)
                * `FieldForm` - Likely implemented later down the line but changing user information usually pops up another modal to change a specific piece of information that updates only one user field (i.e. username) and also requires current password
        * `UserIndex` - Filling up the rest of the screen, shows all users on server
            * `UserIndexItem` - Links inside `ServerIndex` that show user pic, username, and option to message user
* `/channels/@me/:channel_id`
    * `Main`
        * `ServerIndex`
            * `ServerIndexItem`
            * `ServerForm`
        * `ChannelIndex`
            * `ChannelIndexItem`
        * `CurrentUserOptions`
            * `CurrentUserForm`
                * `FieldForm`
        * `MessageIndex` - Filling up the rest of the screen, shows all messages in private channel
            * `MessageIndexItem` - Messages inside `ServerIndex` that show message body, user username, user profile pic, and when message was created and/or edited
* `/channels/:server_id/:channel_id`
    * `Main`
        * `ServerIndex`
            * `ServerIndexItem`
            * `ServerForm`
        * `ChannelIndex` - Same component but now displays text channels within server. When user accesses a server, the first channel will always be selected as well (therefore displaying said text channel's messages). Also includes button to create new text channel.
            * `ChannelIndexItem` - Same component but Links now simply display channel names and route to appropriate `/channels/:server_id/:channel_id`
            * `ChannelForm` - Modal to create new text channel (and potentially later voice channel). Created through `POST /api/text_channels`
        * `CurrentUserOptions`
            * `CurrentUserForm`
                * `FieldForm`
        * `MessageIndex` - No functional difference
            * `MessageIndexItem` - No functional difference