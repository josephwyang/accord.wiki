## users
| column name       | data type | details                    |
|-------------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `username`        | string    | not null, limit: 32        |
| `email`           | string    | not null, indexed, unique  |
| `password_digest` | string    | not null                   |
| `image_url`       | string    |                            |
| `date_of_birth`   | date      |                            |
| `tag`             | string    | not null, limit: 4         |
| `phone_number`    | string    | indexed, unique, limit: 11 |
| `session_token`   | string    | not null, indexed, unique  |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datatime  | not null                   |

+ `username` has a minimum length of 2
+ `tag` has a minimum length of 4
+ index on `[:username, :tag], unique: true`
+ passwords (used to create `password_digests`) has a minimum length of 6

## friendships
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `user_id` references `users`
+ `friend_id` references `users`
+ index on `[:user_id, :friend_id], unique: true`

## servers
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `image_url`  | string    |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

## channels
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `server_id`  | integer   | not null, indexed     |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

## memberships 
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `server_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `user_id` references `users`
+ `server_id` references `servers`
+ index on `[:user_id, :server_id], unique: true`

## dms
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `friend_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `user_id` references `users`
+ `friend_id` references `users`
+ index on `[:user_id, :friend_id], unique: true`

## messages
| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| `id`                 | integer   | not null, primary key |
| `sender_id`          | integer   | not null, indexed     |
| `replied_message_id` | integer   | indexed               |
| `chat_id`            | integer   | not null, indexed     |
| `chat_type`          | string    | not null              |
| `body`               | text      | not null, limit: 2000 |
| `created_at`         | datetime  | not null              |
| `updated_at`         | datatime  | not null              |

+ `sender_id` references `users`
+ `replied_message_id` references `messages`
+ `chat_id` references `chats`
+ `chat_type` can be "Channel" or "DM" to utilize polymorphic associations


## reactions
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `reactor_id` | integer   | not null, indexed     |
| `message_id` | integer   | not null, indexed     |
| `emoji`      | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `reactor_id` references `users`
+ `message_id` references `messages`
+ index on `[:reactor_id, :message_id], unique: true`