# Database Schema


##  `users`

| column name  | data type  | details  |
|---|:---:|---|
| `id`  |  integer | not null, primary key  |
| `fname`  |  string | not null |
| `lname`  |  string | not null |
| `email`  | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  |  not null, indexed, unique |
| `created_at`  |datetime   | not null  |
| `updated_at`  |  datetime |  not null |

* index on `email`, unique: true 
* index on `session_token`, unique: true

## `businesses`

| column name  | data type  | details  |
|---|:---:|---|
| `id`  |  integer | not null, primary key  |
| `name`  |  string | not null, indexed  |
| `address`  | text  | not null, indexed, unique  |
| `phone`  | string  | not null, unique |
| `url`  | string  |  |
| `price`  | integer  |  not null |
| `created_at`  |datetime   | not null  |
| `updated_at`  |  datetime |  not null |

* index on `name`, unique: true
* index on `address`, unique: true
* index on `owner_id`


## `reviews`

| column name  | data type  | details  |
|---|:---:|---|
| `id`  |  integer | not null, primary key  |
| `rating`  |  integer | not null, indexed  |
| `description`  | text  |   |
| `author_id`  | integer  | not null, indexed, foreign key |
| `business_id`  | integer  |  not null, indexed, foreign key |

* `author_id` references `users`
* `business_id` references `businesses`
* index on `[:author_id, business_id], unique: true`
* index on `author_id`
* index on `business_id`
* index on `price_of_business`


## `categories`

| column name  | data type  | details  |
|---|:---:|---|
| `id`  |  integer | not null, primary key  |
| `title`  |  integer | not null, indexed  |


## `categorizing`

| column name  | data type  | details  |
|---|:---:|---|
| `id`  |  integer | not null, primary key  |
| `category_id`  |  integer | not null, indexed  |
| `business_id`  | integer  |  not, null, indexed |
* `category_id` references `categories`
* `business_id` references `businesses`
* index on `[:category_id, business_id], unique: true`
* index on `category_id`
* index on `business_id`
