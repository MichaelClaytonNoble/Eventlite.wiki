## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - create a user account

### `follows`
* `POST /api/follows/` -like an event
* `GET /api/follows/` -get all follows for the current user. 
* `DELETE /api/follows/:follow_id` -unlike an event

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out
* `POST /api/sessions/find` - find a user account associated with an email address

### `events`
* `POST /api/events/` - create an event
* `PATCH /api/events/:event_id` - update an event
* `GET /api/events` - get all events
* `GET /api/events/getByType` - get events by a column value
* `GET /api/events/getMineByType` - get current users events by a column value
* `DELETE /api/events/:event_id` - delete an event

### `tickets`
* `POST /api/tickets/` - creates a new ticket for an event
* `PATCH /api/tickets/:ticket_id` - update a ticket
* `DELETE /api/tickets/:ticket_id` - destroy a ticket
* `GET /api/tickets/:ticket_id` - returns a ticket
* `GET /api/tickets` - get all tickets of an event
* `GET /api/tickets/myIndex` - get all tickets of a current user 

### `registrations`
* `POST /api/registrations` - register current user for an event 
* `GET /api/registrations/:registration_id` - get a registration for the current user
* `GET /api/registrations` - get all registrations for current user
* `DELETE /api/registrations/:registration_id` - unregister for an event 
* `PATCH /api/registrations/:registration_id` - update a registration

### `featured_collections`
* `GET /api/featured_collections` - retrieve all featured collections

### `categories`
* `GET /api/categories` - retrieve entire list of event categories
