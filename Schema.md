## Postgres Database Schema
### `users`
--------------------------------------------------------------
| column name      |  data type  |  details                  |
|------------------|-------------|---------------------------|
| `id`             |    int      | not null, primary key     |   
| `username`       |   string    | not null, indexed, unique |
| `email`          |   string    | not null, indexed, unique | 
| `password_digest`|   string    | not null                  |
| `created_at`     |  datetime   | not null                  |
| `updated_at`     |  datetime   | not null                  |
--------------------------------------------------------------

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many friends`
* `has_many serversJoined`
* `has_many servsersOwned`

### `servers`
--------------------------------------------------------------
| column name      |  data type  |  details                  |
|------------------|-------------|---------------------------|
| `id`             |    int      | not null, primary key     |
| `serverName`     |   string    | not null, indexed, unique |
| `owner`          |   string    | not null                  | 
| `created_at`     |  datetime   | not null                  |
| `updated_at`     |  datetime   | not null                  |
--------------------------------------------------------------


* index on `serverName, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many channels`
* `has_many members`
* `belongs_to owner`

### `messages`

--------------------------------------------------------------
| column name      |  data type  |  details                  |
|------------------|-------------|---------------------------|
| `id`             |    int      | not null, primary key     |
| `body`           |   string    | not null                  |
| `writer`         |   string    | not null, foreign_key     |
| `context`        |   string    | not null                  | 
| `created_at`     |  datetime   | not null                  |
| `updated_at`     |  datetime   | not null                  |
--------------------------------------------------------------


* `belongs_to writer`
* `belongs_to context`



### `chats`

--------------------------------------------------------------
| column name      |  data type  |  details                  |
|------------------|-------------|---------------------------|
| `id`             |    int      | not null, primary key     |
| `chatName`       |   string    | not null                  |
| `members`        |   string    | not null                  | 
| `created_at`     |  datetime   | not null                  |
| `updated_at`     |  datetime   | not null                  |
--------------------------------------------------------------


* `has_many members`
* `has_many messages`

### `channels`

--------------------------------------------------------------
| column name      |  data type  |  details                  |
|------------------|-------------|---------------------------|
| `id`             |    int      | not null, primary key     |
| `channel_name`   |   string    | not null                  |
| `server`         |   string    | not null, foreign_key     | 
| `created_at`     |  datetime   | not null                  |
| `updated_at`     |  datetime   | not null                  |
--------------------------------------------------------------


* `belongs_to server`
* `has_many messages`

