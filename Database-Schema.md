# `businesses`
| Column Name   | Data Type        | Validations |
| ------------- |:----------------:| -----------:|
| `id`          | integer          | not null, primary key |
| `name`        | text             | not null           |
| `owner_id`    | integer          | not null        |
| `description` | text             | not null        |
| `image_url`   | string           | not null        |
| `rating`      | float            |       |
| `created_at`  | datetime         | not null       |
| `updated_at`  | datetime         | not null     |