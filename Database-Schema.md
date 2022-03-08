### `users`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|    `first_name `  |   string  |     not null, indexed     |
|    `last_name`    |   string  |     not null, indexed     |
|    `pronouns`   |  string |          optional         |
|    `headline`   |  string |          optional         |
|    `location`   |  string |          optional         |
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
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |

### `educations`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|      `school`       |    string   |            not null            |
|      `degree`       |    string   |            optional            |
|      `field`       |    string   |            optional            |
|      `activities`       |    text   |            optional            |
|      `description`       |    text   |            optional            |
|      `start_date`       |    string   |            not null            |
|      `end_date`       |    string   |            not null            |
|     `user_id`     |  integer  | not null, indexed, foreign key |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |

### `experiences`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|      `title`       |    string   |            not null            |
|      `employment_type`       |    string   |            optional            |
|      `company`       |    string   |            not null            |
|      `location`       |    string   |            optional            |
|      `headline`       |    string   |            optional            |
|      `industry`       |    string   |            optional            |
|      `description`       |    text   |            optional            |
|      `start_date`       |    string   |            not null            |
|      `end_date`       |    string   |            optional            |
|     `user_id`     |  integer  | not null, indexed, foreign key |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |


### `connections`
|   Column Name   | Data Type |          Details          |
|:---------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|     `follower_id`     |  integer  | not null, indexed, foreign key |
|     `followee_id`     |  integer  | not null, indexed, foreign key |
|    `created_at`   |  datetime |             not null           |
|    `updated_at`   |  datetime |             not null           |