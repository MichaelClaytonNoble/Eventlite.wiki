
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
|               |             |                       |
| location_id   | integer     | not null              |
| address       | string      |                       |
| venue         | string      |                       |
| recurring     | boolean     |                       |
| start         | timestamp   | not null              |
| end           | timestamp   | not null              |
| display_start | boolean     |                       |
| display_end   | boolean     |                       |
| time_zone     | timestamptz | not null
| creator_id    | integer     | not null, foreign key |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `events` belongs to `users` as creator_id
* `events` belongs to `location` as location_id
* `events` has one `categories`
* `events` has one `locations`
* `events` has many `tickets`
* `events` has many `users` as attendees through `tickets`
* `events` has many `users` as followees through `follows`

# `locations`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| location      | string      | not null              |
| online        | boolean     | not null              |
| tba           | boolean     | not null              |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `locations` has one `events`

# `categories`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| name          | string      | not null              |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `categories` has many `events` through `event_categories`

# `event_categories`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| event_id      | integer     | not null, foreign key |
| category_id   | integer     | not null, foreign key |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `event_categories` has many `events` using FK: event_id
* `event_categories` has one `category` using FK: category_id

# `follows`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| user_id       | integer     | not null, foreign key |
| event_id      | integer     | not null, foreign key |
|               |             |                       |
| created_at    | datetime    | not null              |
| updated_at    | datetime    | not null              |
* `follows` has many `users` as followers using FK: user_id
* `follows` has many `events` using FK: event_id


# `tickets`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| quantity      | integer     | not null              |
| price         | integer     | not null              |
| name          | string      | not null              |
| event_id      | integer     | not null, foreign key |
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














