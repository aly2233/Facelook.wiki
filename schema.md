## `Users`
| **Column Name**     | **Data Type** | **Details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `email`          | string    | not null, unique, indexed |
| `session_token`   | string    | not null, unique, indexed |
| `birthday`        | datetime  |                           |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |