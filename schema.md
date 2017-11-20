# Database Schema
## `users`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null |
| `contact_number` | integer |  |
| `stocks_value` | integer | not null |
| `cash_value` | integer | not null |
| `portfolio_value` | integer | not null |

## `company`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `symbol` | string | not null, indexed |
| `biography` | text |  |
| `ceo` | string |  |
| `founding_year` | integer |  |
| `employees` | integer |  |
| `hq_location` | string |  |

## `shares`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `company_id` | integer | not null, indexed |
| `num_shares` | integer | not null, indexed |

## `watchlist`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `company_id` | integer | not null, indexed |
