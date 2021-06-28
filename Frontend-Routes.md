## Frontend Routes
* `/`
    * Not logged in:
        * `Splash`
    * Logged in:
        * `ServerIndex`
            * `ServerIndexItem`
        * `UserSettings`
* `/login`
    * `Splash`
        * `LoginForm`
* `/signup`
    * `Splash`
        * `LoginForm`
* `/servers/:serverId`
    * `ServerIndex`
        * `ServerIndexItem`
    * `ChannelIndex`
        * `ChannelIndexItem`
    * `UserSettings`
* `/servers/:serverId/channels/:channelId`
    * `ServerIndex`
        * `ServerIndexItem`
    * `ChannelIndex`
        * `ChannelIndexItem`
    * `MessageIndex`
        * `MessageIndexItem`
    * `MessageForm`
    * `UserSettings`