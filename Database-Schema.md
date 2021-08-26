### `users`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|    `first_name `  |   string  |     not null, indexed     |
|    `last_name`    |   string  |     not null, indexed     |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |

### `posts`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|      `body`       |    text   |            not null            |
|     `user_id`     |  integer  | not null, indexed, foreign key |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |

### `comments`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|      `body`       |    text   |            not null            |
|     `user_id`     |  integer  | not null, indexed, foreign key |
|     `post_id`     |  integer  | not null, indexed, foreign key |
|`parent_comment_id`|  integer  |      indexed, foreign key      |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |

### `likes`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|     `user_id`     |  integer  | not null, indexed, foreign key |
|     `post_id`     |  integer  | not null, indexed, foreign key |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |