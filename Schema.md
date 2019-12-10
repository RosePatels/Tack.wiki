## `Users`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`     | string      |   not null, indexed |
| `email`     | string      |   not null, indexed, unique |
| `avatar_url`     | string      |   not null |
| `password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `name` is indexed
* `email` is indexed, unique: true
* `session_token` is indexed, unique: true

## `Channels`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `author_id`     | integer      |   not null, indexed, foreign_key |
| `description`     | string      |   not null |
| `private`     | boolean      |   not null |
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
| `messageable_id` | integer      |    not null, indexed, foreign_key |
| `messageable_type` | string     |    not null |
| `body` | description      |    not null |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `author_id` is indexed, references users
* `channel_id` is indexed, references channels


## `Channel_Memberships`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `channel_id`     | integer      |   not null, indexed, foreign_key |
| `user_id`     | integer     |   not null, indexed, foreign_key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `channel_id` is indexed, references channels
* `user_id` is indexed, references users

## `DM_Conversations`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer | not null, indexed, foreign_key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

## `DM_Conversation_Memberships`
| Column Type      | Data Type         | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `dm_conversation_id`     | integer      |   not null, indexed, foreign_key |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime      |    not null |

* `dm_conversation_id` is indexed, references channels

