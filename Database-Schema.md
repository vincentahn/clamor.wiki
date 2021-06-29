# Postgres Database Schema

## users

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| username  | string  | not null, indexed, unique |
| password_digest  | string  | not null |
| session_token  | string  | not null, indexed, unique |
| profile_pic  | varbinary  | not null |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* session_token and profile_pic will need to be ensured

## server

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| founder_id  | integer  | not null, indexed, foreign_key |
| user_ids  | integer  | not null, array: true, foreign_key |
| server_pic  | varbinary  | not null |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* server_pic will need to be ensured

## txt_ch (text channel)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| server_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

## txt_ch_msg (text channel message)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| body  | string  | not null |
| channel_id  | integer  | not null, indexed, foreign_key |
| author_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* channel_id references txt_channel.id

## dm_ch (direct messaging channel)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| user_ids  | integer  | not null, array, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |

## dm

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| body  | string  | not null |
| channel_id  | integer  | not null, indexed, foreign_key |
| author_id  | integer  | not null, indexed, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
* channel_id references dm_ch.id

# Bonus

## vo_ch (voice over channel)

| Column Name  | Data Type | Additional Properties |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name  | string  | not null, indexed |
| server_id  | integer  | not null, indexed, foreign_key |
| user_ids  | integer  | not null, array, foreign_key |
| created_at (timestamps)  | datetime  | not null |
| updated_at (timestamps)  | datetime  | not null |
