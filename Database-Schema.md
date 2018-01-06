# `businesses`
| Column Name   | Data Type        | Validations |
| ------------- |:----------------:| -----------:|
| `id`          | integer          | not null, primary key |
| `name`        | text             | not null, indexed     |
| `owner_id`    | integer          | not null     |
| `description` | text             | not null     |
| `image_url`   | string           |       |
| `rating`      | float            |       |
| `website_url` | string           |       |
| `phone_number`| integer          | not null     |
| `address`     | string           | not null     |
| `city`        | string           | not null, indexed |
| `state`       | string           | not null, indexed |
| `zipcode`     | integer          | not null, indexed |
| `lat`         | float            | not null     |
| `long`        | longitude        | not null     |
| `created_at`  | datetime         | not null     |
| `updated_at`  | datetime         | not null     |

* `owner_id` references `users` 

# `users`
| Column Name   | Data Type        | Validations |
| ------------- |:----------------:| -----------:|
| `user_id`     | integer          | not null, primary key |
| `username`    | string           | not null           |
| `password_digest`| integer       | not null        |
| `session_token`| text            | not null        |
| `created_at`  | datetime         | not null       |
| `updated_at`  | datetime         | not null     |

# `reviews`
| Column Name   | Data Type        | Validations |
| ------------- |:----------------:| -----------:|
| `id`          | integer          | not null, primary key |
| `user_rating` | integer          | not null |
| `body`        | text             |      |
| `business_id` | integer          | not null, foreign key |
| `author_id`   | integer          | not null, foreign key |
| `profile_image_url` | string     |      |
| `created_at`  | datetime         | not null |
| `updated_at`  | datetime         | not null |

* `author_id` references `users` 
