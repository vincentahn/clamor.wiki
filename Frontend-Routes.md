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
            * `ServerForm` - Overlay accessed through one of the links inside `ServerIndex`. Can call `POST /api/servers`
        * `ChannelIndex` - Right of `ServerIndex` and above `CurrentUserOptions`, displays "Users" option and private channel servers user is involved with
            * `ChannelIndexItem` - Links inside `ChannelIndex` that show channel pic and represent links to `channels`@me`
        * `UserIndex` - Filling up the rest of the screen, shows all users on server
            * `UserIndexItem` - Links inside `ServerIndex` that show user pic, username, and option to message user
        * `CurrentUserOptions` - Below `ChannelIndex`, a small component displaying current user profile pic and leading towards `CurrentUserForm`
            * `CurrentUserForm` - Overlay that leads to options like Log Out button (calls `DELETE /api/session`), changing user information (calls `PATCH /api/users/:id`), and deleting account (calls `DELETE /api/users/:id`)

  

* `/servers/:serverId`
    * `ServerIndex`
        * `ServerIndexItem`
        * `ServerForm`
    * `ChannelIndex`
        * `ChannelIndexItem`
        * `ChannelForm`
    * `UserSettings`
* `/channels/:serverId/:channelId`
    * `ServerIndex`
        * `ServerIndexItem`
        * `ServerForm`
    * `ChannelIndex`
        * `ChannelIndexItem`
        * `ChannelForm`
    * `MessageIndex`
        * `MessageIndexItem`
    * `MessageForm`
    * `UserSettings`
* `/private/:channelId`
    * `ServerIndex`
        * `ServerIndexItem`
        * `ServerForm`
    * `UserIndex`
        * `UserIndexItem`
    * `MessageIndex`
        * `MessageIndexItem`
    * `MessageForm`
    * `UserSettings`