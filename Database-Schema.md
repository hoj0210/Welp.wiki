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
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* users have many reviews

## `businesses`
| Column Name       | DataType | Info                  |
|-------------------|----------|-----------------------|
| `id`              | integer  | not null, primary key |
| `name`            | string   | not null, indexed     |
| `address`         | string   | not null, unique      |
| `state`           | string   | not null              |
| `city`            | string   | not null              |
| `zip_code`        | integer  | not null              |
| `open`            | datetime | not null              |
| `close`           | datetime | not null              |
| `phone_num`       | string   | not null              |
| `website`         | string   |                       |
| `price_range`     | string   | not null              |
| `longitude`       | float    | not null, indexed     |
| `latitude`        | float    | not null, indexed     |
| `created_at`      | datetime | not null              |
| `updated_at`      | datetime | not null              |

* business has many reviews
* business has many categories

## `reviews`
| Column Name   | DataType | Info                  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `rating`      | integer  | not null              |
| `message`     | text     | not null              |
| `user_id`     | integer  | not null, indexed, foreign key |
| `business_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |

* reviews belong to a user
* reviews belong to a business

## `categories`
| Column Name  | DataType | Info                  |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `name`       | string   | not null, unique      |
| `created_at` | datetime   | not null              |
| `updated_at` | datetime   | not null              |

* category has many businesses

## `business_categories`
| Column Name   | DataType | Info                  |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `category_id` | integer  | not null, indexed, foreign key |
| `business_id` | integer  | not null, indexed, foreign key |
| `created_at`  | datetime   | not null              |
| `updated_at`  | datetime   | not null              |

* join table belongs to a business
* join table belongs to a category