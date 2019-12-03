## `Users`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `email`     | string      |   not null, indexed, unique |
| `password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `email` is indexed, unique: true
* `session_token` is indexed, unique: true

## `Channels`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `author_id`     | integer      |   not null, indexed, foreign_key |
| `title` | string      |    not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `author_id` is indexed, references users
* `title` is indexed, unique: true


## `Messages`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `author_id`     | integer      |   not null, indexed, foreign_key|
| `channel_id` | integer      |    not null, indexed, foreign_key |
| `body` | description      |    not null |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `author_id` is indexed, references users
* `channel_id` is indexed, references channels

