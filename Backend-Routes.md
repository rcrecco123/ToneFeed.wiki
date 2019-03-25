# Backend Routes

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