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

### Associations
* referenced by `servers`
```
has_many :servers
  foreign_key: :founder_id,
  class_name: 'Server'
```
* referenced by `txt_ch_msgs`
```
belongs_to :textChannelMessage,
  foreign_key: :author_id,
  class_name: 'TextChannelMessage'
```

## servers

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| founder_id  | integer  | not null, indexed, foreign_key |
| user_ids  | integer  | array: true, foreign_key |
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
* referenced by `txt_chs`
```
has_many :txt_chs,
  foreign_key: :server_id,
  class_name: 'TextChannel'
```
* referenced by `pri_chs`
```
has_many :pri_chs,
  foreign_key: :server_id,
  class_name: 'PrivateChannelMessage'
```

## txt_chs (text channel)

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
* referenced by `txt_ch_msgs`
```
belongs_to :server,
  foreign_key: :server_id,
  class_name: 'PrivateChannelMessage'
```

## txt_ch_msgs (text channel message)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| body  | string  | not null |
| channel_id  | integer  | not null, indexed, foreign_key |
| author_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `channel_id` references `txt_chs`
```
belongs_to :textChannel,
  foreign_key: :channel_id,
  class_name: 'TextChannel'
```
* `author_id` references `users`
```
belongs_to :author,
  foreign_key: :author_id,
  class_name: 'User'
```

## pri_chs (private channel)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| user_ids  | integer  | not null, array, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |



## pri_msgs

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| body  | string  | not null |
| channel_id  | integer  | not null, indexed, foreign_key |
| author_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

### Associations
* `channel_id` references `pri_chs`
```
belongs_to :privateChannel,
  foreign_key: :channel_id,
  class_name: 'PrivateChannel'
```
* `author_id` references `users`
```
belongs_to :author,
  foreign_key: :author_id,
  class_name: 'User'
```

# Bonus

## vo_chs (voice over channel)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| server_id  | integer  | not null, indexed, foreign_key |
| user_ids  | integer  | not null, array, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
