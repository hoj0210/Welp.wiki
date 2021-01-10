## `users`
| Column Name       | DataType | Info                      |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `fname`           | string   | not null                  |
| `lname`           | string   | not null                  |
| `email`           | string   | not null, indexed, unique |
| `zip_code`        | integer  | not null                  |
| `birthday`        | date     |                           |
| `created_at`      | string   | not null                  |
| `updated_at`      | string   | not null                  |

* users will have many reviews

## `businesses`
| Column Name       | DataType | Info                  |
|-------------------|----------|-----------------------|
| `id`              | integer  | not null, primary key |
| `name`            | string   | not null, indexed     |
| `address`         | string   | not null, unique      |
| `state`           | string   | not null              |
| `city`            | string   | not null              |
| `zip_code`        | integer  | not null              |
| `hours_operation` | string   | not null              |
| `phone_num`       | integer  | not null              |
| `website`         | string   | not null              |
| `price_range`     | integer  | not null              |
| `created_at`      | string   | not null              |
| `updated_at`      | string   | not null              |

* business has many reviews
* business has many categories

## `reviews`
| Column Name   | DataType | Info                  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `rating`      | integer  | not null              |
| `message`     | text     | not null              |
| `user_id`     | integer  | not null, foreign key |
| `business_id` | integer  | not null, foreign key |
| `created_at`  | string   | not null              |
| `updated_at`  | string   | not null              |

* reviews belong to a user
* reviews belong to a business

## `categories`
| Column Name  | DataType | Info                  |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `name`       | string   | not null, unique      |
| `created_at` | string   | not null              |
| `updated_at` | string   | not null              |

* category has many businesses

## `business_categories_join`
| Column Name   | DataType | Info                  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `category_id` | integer  | not null, foreign key |
| `business_id` | integer  | not null, foreign key |
| `created_at`  | string   | not null              |
| `updated_at`  | string   | not null              |

* join table will belong to a business
* join table will belong to a category