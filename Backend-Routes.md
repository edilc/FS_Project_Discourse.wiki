# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns user information, mutual servers, and button to friend or unfriend that 
user.
* `POST /api/users` - Sign up

### `chats`
* `GET /api/chats` - displays chat history
* `POST /api/chats` - adds to chat history as signed in user
* `DELETE /api/chats` - removes chat from log

### `servers`
* `GET /api/servers/` - displays all joined servers
* `GET /api/servers/:server_id` - displays all channels within a server
* `GET /api/servers/:server_id/:channel_id` - displays chat history for server channel
* `POST /api/servers/` - creates a server
* `POST /api/servers/:server_id/ ` - creates a channel within a specific server
* `POST /api/servers/:server_id/:channel_id` - creates a message within a specific server channel
* `DELETE /api/servers` - removes user from server if not owner, otherwise deletes the server

