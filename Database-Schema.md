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
* index on `username`
* index on `email`
* index on `session token`

## `Posts`
| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `author_id`     | integer       | not null, indexed, foreign key |
| `body`          | text          | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* `author_id` is a foreign key for the `Users` table
* index on `author_id`

## `Comments`
| **Column Name**     | **Data Type** | **Details**           |
|---------------------|---------------|-----------------------|
| `id`                | integer       | not null, primary key |
| `author_id`         | integer       | not null, indexed, foreign key |
| `post_id`           | integer       | not null, indexed, foreign key |
| `parent_comment_id` | integer       | not null, indexed, foreign key |
| `body`              | text          | not null              |
| `created_at`        | datetime      | not null              |
| `updated_at`        | datetime      | not null              |
* `author_id` is a foreign key for the `Users` table
* `post_id` is a foreign key for the `Posts` table
* `parent_comment_id` is a foreign key for the `Comment` table
* index on `author_id`
* index on `post_id`
* index on `parent_comment_id`

## `Likes`
| **Column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `liker_id`      | integer       | not null, foreign key, indexed |
| `liked_id`      | integer       | not null, foreign key, indexed |
| `liked_type`     | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `liker_id` is a foreign key for the `Users` table
* `liked_id` is a foreign key for either the `Posts` or the `Comments` table
* `liked_type` shows whether the like is on a post or a comment
* index on `liker_id`
* index on `liked_id`