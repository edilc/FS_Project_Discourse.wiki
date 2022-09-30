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
* `GET /api/servers/` - displays server channels and users
* `GET /api/servers/channel` - displays chat history for server channel
* `POST /api/servers/channel` - adds to server message history in a specific channel
* `DELETE /api/servers` - removes user from server if not owner, otherwise deletes the server
