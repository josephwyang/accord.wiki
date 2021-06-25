## users
| column name       | data type | details                    |
|-------------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `username`        | string    | not null, limit: 32        |
| `email`           | string    | not null, indexed, unique  |
| `password_digest` | string    | not null                   |
| `date_of_birth`   | date      |                            |
| `tag`             | string    | not null, limit: 4         |
| `phone_number`    | string    | indexed, unique, limit: 11 |
| `session_token`   | string    | not null, indexed, unique  |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datatime  | not null                   |

+ `username` has a minimum length of 2
+ index on `[:username, :tag], unique: true`
+ `tag` has a minimum length of 4
+ passwords (used to create `password_digests`) has a minimum length of 6

## friends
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
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

## members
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
| `user_a_id`  | integer   | not null, indexed     |
| `user_b_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `user_a_id` references `users`
+ `user_b_id` references `users`
+ index on `[:user_a_id, :user_b_id], unique: true`

## messages
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `sender_id`  | integer   | not null, indexed     |
| `body`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `sender_id` references `users`

## reactions
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `sender_id`  | integer   | not null, indexed     |
| `message_id` | integer   | not null, indexed     |
| `emoji`      | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datatime  | not null              |

+ `sender_id` references `users`
+ `message_id` references `messages`
+ index on `[:sender_id, :message_id], unique: true`