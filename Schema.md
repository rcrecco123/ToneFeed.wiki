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

## tracks
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `user_id` | integer | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

## comments
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `author_id` | integer | null: false |
| `track_id` | integer | null: false |
| `body` | text | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

## likes
| column name | type | description |
| --- | --- | --- |
| `id` | integer | null: false |
| `track_id` | text | null: false |
| `created_at` | datetime | null: false |
| `updated_at` | datetime | null: false |

* index [`id, track_id`], unique: true