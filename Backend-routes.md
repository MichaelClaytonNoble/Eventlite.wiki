## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `follows`
* `GET /api/follows/:user_id` - find all of a users followed events

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `events`
* `POST /api/events/` - create an event
* `GET /api/events/:id` - retrieve an events information

### `users_events`
* `GET /api/users_events/:user_id` - retrieve a users events they have attended or are attending

### `tickets`
* `GET /api/tickets/:id` - returns the remaining amount of tickets that an event can sell 
* `POST /api/tickets/` - creates a new ticket for an event

### `events_tickets`
* `POST /api/events_tickets` - allows a user to buy a ticket
