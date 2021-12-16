## users

| Column Name  | Data Type  | Details  |
|---|---|---|
| `id`  | integer  | not null, primary key  | 
| `email`  | string  |  not null, indexed, unique|
| `password_digest`  | string  |  not null  |
|  `first_name` | string  | not null, indexed  |
| `last_name`  | string  | not null, indexed  |
|  `session_token` |  string | not null, indexed, unique  |
| `bio` | string | optional |
| `created_at ` | datetime | not null |
| `updated_at ` | datetime | not null |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `first_name` , `last_name`

## listings

| Column Name  | Data Type  | Details  |
|---|---|---|
| `id`  | integer  | not null, primary key  | 
| `host_id` | integer   |  not null, indexed, foreign_key |
| `title`  |   |   |
| `body`  |   |   |
| `body`  |   |   |
| `body`  |   |   |