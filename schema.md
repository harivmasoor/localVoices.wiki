# localVoices Database Schema

## `users`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `profile_picture` | string | optional (URL or binary data) |
| `zipcode` | string | indexed |
| `state_residence` | string | not null, indexed |
| `worldID_sub` | string | indexed, unique (World ID unique identifier) |
| `worldID_token` | string | (Stored token for World ID authentication) |
| `worldID_refresh_token` | string | (Stored refresh token for World ID authentication) |
| `worldID_token_expiry` | datetime | (Stored refresh token for World ID authentication) |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `username`, unique: true
- index on `email`, unique: true
- index on `session_token`, unique: true
- has many `remarks`
- has many `comments`
- has many `upvotes`
- has many `shared_bills`
- has many `poll_votes`

---

## `remarks`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `body` | text | not null |
| `author_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `author_id` references `users`
- has many `comments`
- has many `upvotes`

---

## `comments`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `body` | text | not null |
| `author_id` | bigint | not null, indexed, foreign key |
| `remark_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `author_id` references `users`
- `remark_id` references `remarks`
- has many `upvotes`

---

## `upvotes`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed, foreign key |
| `upvotable_id` | bigint | not null, indexed |
| `upvotable_type` | string | not null, indexed | 
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `user_id` references `users`
- Polymorphic association with `remarks` and `comments`

#### BONUS FEATURES ####
---

## `bills`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `title` | string | not null |
| `summary` | text | |
| `recent_actions` | text | |
| `state` | string | indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `state`
- has one `poll`
- has many `shared_bills`

---

## `shared_bills`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed, foreign key |
| `bill_id` | bigint | not null, indexed, foreign key |
| `commentary` | text | |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `user_id` references `users`
- `bill_id` references `bills`
- has many `upvotes`

---

## `officials`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `name` | string | not null |
| `bio` | text | |
| `contact_info` | text | |
| `state` | string | indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `state`
- has many `users` through `officials_users`

---

## `officials_users`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `official_id` | bigint | not null, indexed, foreign key |
| `user_id` | bigint | not null, indexed, foreign key |

- `official_id` references `officials`
- `user_id` references `users`

---

## `polls`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `bill_id` | bigint | not null, indexed, foreign key |
| `yes_votes` | integer | default: 0 |
| `no_votes` | integer | default: 0 |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `bill_id` references `bills`
- has many `poll_votes`

---

## `poll_votes`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `user_id` | bigint | not null, indexed, foreign key |
| `poll_id` | bigint | not null, indexed, foreign key |
| `vote_choice` | string | not null (either 'Yes' or 'No') |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `user_id` references `users`
- `poll_id` references `polls`
