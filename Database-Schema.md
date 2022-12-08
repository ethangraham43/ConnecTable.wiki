## `users`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `first_name`  | string  | not null |
| `last_name`  | string  | not null |
| `username`  | string  | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string  | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many reservations`
- `has_many favorited_restaurants`
- `has_many reviews`


## `restaurants`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `name`  | string  | not null, indexed, unique |
| `address` | string | not null, indexed, unique |
| `price_range` | string | not null |
| `phone_number` | string  | not null, unique |
| `open_time` | datetime | not null |
| `close_time` | datetime | not null |
| `description` | text  | optional |
| `avg_rating` | string  | not null, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `has_many reservations`
- `has_many user_favorites` (through favorites)
- `has_many reviews`


## `reservations`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `user_id`  | bigint  | not null, foreign key, indexed |
| `restaurant_id`  | bigint  | not null, foreign key, indexed |
| `date` | string | not null, indexed |
| `time` | datetime | not null, indexed |
| `seats` | integer  | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `belongs_to restaurant`
- `belongs_to user`

## `favorites`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `user_id`  | bigint  | not null, foreign key, indexed |
| `restaurant_id`  | bigint  | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `belongs_to restaurant`
- `belongs_to user`

## `reviews`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `user_id`  | bigint  | not null, foreign key, indexed |
| `restaurant_id`  | bigint  | not null, foreign key, indexed |
| `rating`  | integer | not null, include: [1, 2, 3, 4, 5] |
| `comment` | text  | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
- `belongs_to restaurant`
- `belongs_to user`

## `cuisines`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `name` | string | not null |

## `restaurant cuisines`
| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `cuisine_id`  | integer  | not null, foreign key, indexed |
| `restaurant_id`  | integer  | not null, foreign key, indexed |


