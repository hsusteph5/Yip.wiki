##  `Users`

| column name  | data type  | details  |
|---|---|---|
| `id`  |  integer | not null, primary key  |
| `username`  |  string | not null, indexed  |
| `email`  | string  | not null, indexed, unique  |
| `password_digest`  | string  | not null  |
| `session_token`  | string  |  not null, indexed, unique |
| `created_at`  |datetime   | not null  |
| `updated_at`  |  datetime |  not null |

* index on `username`, unique: true 
* index on `session_token`, unique: true

## `Businesses`

| column name  | data type  | details  |
|---|---|---|
| `id`  |  integer | not null, primary key  |
| `name`  |  string | not null, indexed  |
| `address`  | text  | not null, indexed, unique  |
| `phone`  | string  | not null, unique |
| `url`  | string  |  not null, unique |
| `hours`  | string  |  not null |
| `price`  | integer  |  not null |
| `owner_id`  | integer  |  not null, indexed, unique |
| `created_at`  |datetime   | not null  |
| `updated_at`  |  datetime |  not null |

* index on `owner_id`


## `Review / ratings`

| column name  | data type  | details  |
|---|---|---|
| `id`  |  integer | not null, primary key  |
| `rating`  |  integer | not null, indexed  |
| `description`  | text  |   |
| `author_id`  | integer  | not null, indexed |
| `business_id`  | integer  |  not null, indexed |

* index on `author_id`
* index on `business_id`