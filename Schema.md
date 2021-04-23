
# `users`
| `column_name`   | `data_type` | `options`                 |
|-----------------|-------------|---------------------------|
| id              | integer     | not null, primary key     |
| password_digest | string      | not null                  |
| email           | string      | not null, indexed, unique |
| first_name      | string      | not null                  |
| last_name       | string      | not null                  |
| session_token   | string      | not null, indexed, unique |
|                 |             |                           |
| created_at      | datetime    | not null                  |
| updated_at      | datetime    | not null                  |
* `users` has many `events`
* `users` has many `events` as attended_events through `tickets`
* `users` has many `events` as followed_events through `follows`
* `users` has many `tickets`
* `users` has many `follows`

# `events`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| title         | string      | not null              |
| description   | text        |                       |
| category_id   | integer     | not null, foreign key |
| location      | string      | not null              |
| venue         | string      |                       |
| recurring     | boolean     |                       |
| start         | datetime    | not null              |
| end           | datetime    | not null              |
| timezone      | string      | not null              |
| creator_id    | integer     | not null, foreign key |
| about         | text        |                       |
| organizer     | string      |                       |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `events` belongs to `users` as creator_id
* `events` belongs to `categories`
* `events` has many `tickets`
* `events` has many `users` as attendees through `tickets`
* `events` has many `users` as followees through `follows`
* `events` `locations` inclusion in ["TBA", "ONLINE", "VENUE"]

# `categories`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| name          | string      | not null              |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `categories` has many `events`

# `follows`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| user_id       | integer     | not null, foreign key |
| event_id      | integer     | not null, foreign key |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `follows` belongs to `users`
* `follows` belongs to `events`


# `tickets`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| quantity      | integer     | not null              |
| price         | integer     | not null              |
| name          | string      | not null              |
| event_id      | integer     | not null, foreign key |
| attendee_id
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `tickets` belongs to `events` using FK: event_id
* `tickets` has many `users` as attendees through `users_tickets`

# `users_tickets`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| user_id       | integer     | not null, foreign key |
| ticket_id     | integer     | not null, foreign key |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `users_tickets` belongs to `users` using FK: user_id
* `users_tickets` belongs to `tickets` using FK: ticket_id
* `users_tickets` has many `users` as ticket_holders
* `users_tickets` has many `events` as tickets_events


# `featured_collections`
| `column_name`   | `data_type` | `options`             |
|-----------------|-------------|-----------------------|
| id              | integer     | not null, primary key |
| title           | string      | not null              |
| description     | text        | not null              |
| collection_name | string      | not null              |
|                 |             |                       |
| created_at      | datetime    | not null              |
| updated_at      | datetime    | not null              |













