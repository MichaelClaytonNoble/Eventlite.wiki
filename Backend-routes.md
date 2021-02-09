## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `follows`
* `POST /api/follows/` - create a follow
* `DELETE /api/follows/:follow_id` -delete a follow

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `events`
* `POST /api/events/` - create an event
* `GET /api/events/:event_id` - retrieve an events information
* `DELETE /api/events/:event_id` - delete an event

### `tickets`
* `GET /api/tickets/:ticket_id` - returns the remaining amount of tickets that an event can sell 
* `POST /api/tickets/` - creates a new ticket for an event

### `events_tickets`
* `POST /api/events_tickets` - allows a user to buy a ticket
