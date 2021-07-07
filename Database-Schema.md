# Postgres Database Schema

## users

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| username  | string  | not null, indexed, unique |
| email  | string  | not null, indexed, unique |
| password_digest  | string  | not null |
| birthday | date | not null |
| session_token  | string  | not null, indexed, unique |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* session_token and profile_pic will need to be ensured
    * after_initialize methods will generate random session_token and profile_pic if they were not set
        * session_token will always be randomly generated (as it should not be set by user)

### Associations
* references `servers` indirectly
```
has_many :server_memberships,
  foreign_key: :user_id,
  class_name: 'ServerMembership'

has_many :servers,
  through: :server_memberships,
  source: :servers
```
* references `private_channels` indirectly
```
has_many :private_memberships,
  foreign_key: :user_id,
  class_name: 'PrivateMembership'

has_many :private_channels,
  through: :private_memberships,
  source: :channels
```
* referenced by `messages`
```
has_many :messages,
  foreign_key: :author_id,
  class_name: 'Message'
```
* has `profile_photo`
```
has_one_attached :profile_photo
```

## server_memberships

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| user_id  | integer  | not null, indexed, foreign_key |
| server_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `user_id` references `users`
```
belongs_to :users,
  foreign_key: :user_id,
  class_name: 'User'
```
* `server_id` references `servers`
```
belongs_to :servers,
  foreign_key: :server_id,
  class_name: 'Server'
```

## servers

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| founder_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* server_pic will need to be ensured

### Associations
* `founder_id` references `users`
```
belongs_to :founder,
  foreign_key: :founder_id,
  class_name: 'User'
```
* references `users` indirectly
```
has_many :server_memberships,
  foreign_key: :server_id,
  class_name: 'ServerMembership'

has_many :members,
  through: :server_memberships,
  source: :users
```
* referenced by `text_channels`
```
has_many :text_channels,
  foreign_key: :server_id,
  class_name: 'TextChannel'
```
* has `server_photo`
```
has_one_attached :server_photo
```

## text_channels

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| server_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `server_id` references `servers`
```
belongs_to :server,
  foreign_key: :server_id,
  class_name: 'Server'
```
* referenced by `messages` through polymorphic association with `typeable`
```
has_many :messages,
  as: :typeable
```

## private_memberships

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| user_id  | integer  | not null, indexed, foreign_key |
| channel_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `user_id` references `users`
```
belongs_to :users,
  foreign_key: :user_id,
  class_name: 'User'
```
* `channel_id` references `private_channels`
```
belongs_to :channels,
  foreign_key: :channel_id,
  class_name: 'PrivateChannel'
```

## private_channels

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* references `users` indirectly
```
has_many :private_memberships,
  foreign_key: :channel_id,
  class_name: 'PrivateMembership'

has_many :users
  through: :private_memberships,
  source: :users
```
* referenced by `messages` through polymorphic association with `typeable`
```
has_many :messages,
  as: :typeable
```
* has `channel_photo`
```
has_one_attached :channel_photo
```

## messages

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| body  | string  | not null |
| author_id  | integer  | not null, indexed, foreign_key |
| typeable_id  | bigint  | not null, indexed, foreign_key |
| typeable_type  | string  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `author_id` references `users`
```
belongs_to :author,
  foreign_key: :author_id,
  class_name: 'User'
```
* references `text_channels` and `private_channel` through polymorphic association with `typeable`
```
belongs_to :typeable,
  polymorphic: true
```

# Bonus

# Voice Channel

## users

### Associations
* references `voice_channels` indirectly
```
has_one :voice_channel_membership,
  foreign_key: :user_id,
  class_name: 'VoiceChannelMembership'

has_one :voice_channel,
  through: :voice_channel_membership
  source: :channel
```

## voice_channel_memberships

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| user_id  | integer  | not null, indexed, foreign_key |
| channel_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `user_id` references `users`
```
belongs_to :users,
  foreign_key: :user_id,
  class_name: 'User'
```
* `channel_id` references `voice_channels`
```
belongs_to :voice_channel,
  foreign_key: :channel_id,
  class_name: 'VoiceChannel'
```


## voice_channels

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| server_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `server_id` references `servers`
```
belongs_to :server,
  foreign_key: :server_id,
  class_name: 'Server'
```
* references `users` indirectly
```
has_many :voice_channel_memberships,
  foreign_key: :channel_id,
  class_name: 'VoiceChannelMembership'

has_many :users,
  through: :voice_channel_memberships,
  source: :users
```