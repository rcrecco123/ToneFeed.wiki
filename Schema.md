![](https://static.brusheezy.com/system/resources/previews/000/020/602/non_2x/modern-music-notes-brush-pack-photoshop-brushes.jpg)
# Schema

## users
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `username` | string | null: false, unique |
| `email` | string | null: false, unique |
| `password_digest` | string | null: false |
| `session_token` | string | null: false, unique |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

* index [`id`]
* has_many: tracks
* has_many: comments through: tracks

## tracks
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `user_id` | integer | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

* `user_id` references `user`
* has_many: comments
* has_many: likes

## comments
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `author_id` | integer | null: false |
| `track_id` | integer | null: false |
| `body` | text | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

* has_one: author -`author_id` references `users`
* has_one: track - `track_id` references `tracks`

## likes
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `track_id` | text | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

* has_one: track - `track_id` references `tracks`
* index `[id, track_id]`, unique: true