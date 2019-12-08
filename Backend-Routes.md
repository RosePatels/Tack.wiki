# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### Users
* `POST/` `api/users/` `UsersController#create` - Create new user
* `PATCH/` `api/users/:id` `UsersController#update` - Update user info
* `DELETE/` `api/users/:id` `UsersController#delete` - Delete user

### Session
* `POST/` `api/session/` `SessionsController#create` - Create new session (logging in)
* `DELETE/`  `api/session/` `SessionsController#delete` - Destroy session (logging out)

### Channels
* `POST/` `api/channels/` `ChannelsController#create` - Create new channel
* `PATCH/`  `api/channels/:id` `ChannelsController#update` - Update Channel
* `GET/`  `api/channels/:id` `ChannelsController#show` - Show Channel
* `DELETE/`  `api/channels/` `ChannelsController#delete` - Delete Channel

### Messages
* `POST/` `api/messages/` `MessagesController#create` - Create new message
* `PATCH/`  `api/message/:id` `MessagesController#update` - Update message
* `GET/`  `api/messages/:id` `ChannelsController#show` - Show Message
* `DELETE/`  `api/messages/:id` `MessagesController#delete` - Delete Message
