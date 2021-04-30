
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
* `users` has many `tickets` as event_tickets through `events` --tickets created for events created by this user
* `users` has many `registrations`
* `users` has many `events` as attended_events through `registrations`
* `users` has many `tickets` through `registrations` --tickets for events this user plans to attend
* `users` has many `follows`
* `users` has many `events` as followed_events through `follows`

# `events`
| `column_name` | `data_type` | `options`             |
|---------------|-------------|-----------------------|
| id            | integer     | not null, primary key |
| title         | string      | not null              |
| description   | text        |                       |
| category_id   | integer     | not null, foreign key |
| location      | string      | not null              |
| venue         | string      |                       |
| recurring     | boolean     | not null              |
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
* `events` has many `registrations`
* `events` has many `users` as attendees through `tickets` through `registrations`
* `events` has many `users` as followers through `follows`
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
| `column_name`      | `data_type` | `options`             |
|--------------------|-------------|-----------------------|
| id                 | integer     | not null, primary key |
| max_quantity       | integer     | not null              |
| price              | integer     | not null              |
| name               | string      | not null              |
| event_id           | integer     | not null, foreign key |
| paid               | boolean     | not null              |
|                    |             |                       |
| created_at         | datetime    | not null              |
| updated_at         | datetime    | not null              |
* `tickets` belongs to `events` 
* `tickets` has many `registrations` 
* `tickets` has many `users` through `registrations`

# `registration`
| `column_name`      | `data_type` | `options`             |
|--------------------|-------------|-----------------------|
| id                 | integer     | not null, primary key |
| quantity_purchased | integer     | not null              |    
| user_id            | integer     | not null, foreign key |
| ticket_id          | integer     | not null, foreign key |   
|                    |             |                       |
| created_at         | datetime    | not null              |
| updated_at         | datetime    | not null              |
* `registrations` belongs to `users` 
* `registrations` belongs to `tickets` 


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













