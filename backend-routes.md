## HTML
- `GET /` roots to `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` signs up the new user and returns their information as the current user
- `GET /api/users/:id` returns the user's information, their friends, the servers they're in, and theirs dms
- `PATCH /api/users/:id` edits the user's information when the user is the current user
- `DELETE /api/users/:id` deletes the user
- `GET /api/users/search` (custom route) returns the user whose username and tag matches the query string

### `session`
- `POST /api/session` logs in and returns the current user's information
- `DELTE /api/session` logs out

### `servers`
- `POST /api/servers` creates a new server
- `GET /api/servers` returns all public servers' name and genre
- `GET /api/servers/:server_id` returns the server's information, its members, and its channels
- `UPDATE /api/servers/:server_id` edits the server
- `DELETE /api/servers/:server_id` deletes the server and all of its memberships, channels and messages

### `memberships`
- `POST /api/memberships` adds a new member to a server
- `DELETE /api/memberships/:membership_id` removes the member from a server

### `channels`
- `POST /api/channels` creates a new channel
- `GET /api/channels/:channel_id` returns the channel, its messages, their reactions, and the reactors
- `UPDATE /api/channels/:channel_id` edits the channel's name
- `DELETE /api/channels/:channel_id` deletes the channel and all of its messages

### `dms`
- `POST /api/dms` creates a new dm
- `GET /api/dms/:dm_id` returns the dm, its messages, their reactions, and the reactors
- `DELETE /api/dms/:dm_id` deletes the dm and all of its messages

### `messages`
- `POST /api/messages` sends a new message to either a dm or server channel
- `UPDATE /api/messages/:message_id` edits the message
- `DELETE /api/messages/:message_id` deletes the message

### `reactions`
- `POST /api/reactions` adds a reaction to a message under the current user
- `DELETE /api/dms/:dm_id` removes the current user's reaction to the message