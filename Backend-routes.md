## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `follows`
* `POST /api/follows/` - create a follow
* `DELETE /api/follows/:followId` -delete a follow

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `events`
* `POST /api/events/` - create an event
* `GET /api/events/:eventId` - retrieve an events information
* `DELETE /api/events/:eventId` - delete an event

### `tickets`
* `GET /api/tickets/:id` - returns the remaining amount of tickets that an event can sell 
* `POST /api/tickets/` - creates a new ticket for an event

### `events_tickets`
* `POST /api/events_tickets` - allows a user to buy a ticket
