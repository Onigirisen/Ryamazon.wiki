# Postgres Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `name`            |  string   | not null, indexed, unique |
| `phone_number`    |  integer  | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `name, unique: true`
- index on `email, unique: true`
- index on `phone_number, unique: true`
- index on `session_token, unique: true`
- `has_one cart`
- `has_many reviews`

## `products`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `name`       |  text     | not null                       |
| `price`      |  float    | not null                       |
| `description`|  body     | not null                       |
| `category`   |  string   | not null, indexed              |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `category`
- `has_many reviews`

## `cart`

| column name       | data type | details               |
| :-----------      | :-------: | :-------------------- |
| `id`              |  integer  | not null, primary key |
| `user_id`         |  integer  | not null, indexed     |
| `product_id`      |  integer  | not null, indexed     |
| `number_of_items` |  integer  | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

- index on `user_id`
- index on `product_id`
- `has_many products`
- `belongs_to user`

## `reviews`

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `author_id`  |  integer  | not null, indexed, foreign key |
| `product_id` |  integer  | not null, indexed              |
| `body`       |  text     | not null                       |
| `rating`     |  integer  | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `author_id`, unique: true
- index on `product_id`
- `author_id` references `users`
- `belongs_to author`
- `belongs_to product`

