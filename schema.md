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
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

---

## `remarks`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `id` | bigint | not null, primary key |
| `body` | text | not null |
| `author_id` | bigint | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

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

---

## `officials_users`
| **column name** | **data type** | **details** |
|:----------------|:-------------:|:-----------:|
| `official_id` | bigint | not null, indexed, foreign key |
| `user_id` | bigint | not null, indexed, foreign key |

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
