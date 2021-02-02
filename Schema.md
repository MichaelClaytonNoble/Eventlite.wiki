
# users
| Column Name     | Data Type | Options                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| password_digest | string    | not null                  |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
|                 |           |                           |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

# events
| Column Name      | Data Type | Options               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| title            | string    | not null              |
| description      | text      | not null              |
|                  |           |                       |
| ticket_id        | integer   | not null              |
| event_details_id | integer   | not null              |
|                  |           |                       |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |


# event_details
| Column Name        | Data Type | Options               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| location           | string    | not null              |
| category           | string    | not null
| recurring          | boolean   | not null              |
| start_date         | date      | not null              |
| start_time         | time      | not null              |
| end_date           | date      | not null              |
| end_time           | time      | not null              |
| display_start_time | boolean   | not null              |
| display_end_time   | boolean   | not null              |
|                    |           |                       |
| created_at         | datetime  | not null              |
| updated_at         | datetime  | not null              |
|                    |           |                       |

# follows
| Column Name | Data Type | Options               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| event_id    | integer   | not null              |
|             |           |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
|             |           |                       |


# tickets
| Column Name | Data Type | Options               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| quantity    | integer   | not null              |
| price       | integer   | not null              |
| name        | string    | not null              |
| user_id     | integer   | not null              |
| event_id    | integer   | not null              |
|             |           |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |














