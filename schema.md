# Database Schema
## `users`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null |
| `contact_number` | string |  |
| `stocks_value` | integer | not null |
| `cash_value` | integer | not null |
| `portfolio_value` | integer | not null |
| `image_url` | string |  |

## `company`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `symbol` | string | not null, indexed |
| `market_price` | integer | not null |
| `biography` | text |  |
| `ceo` | string |  |
| `founding_year` | integer |  |
| `employees` | integer |  |
| `hq_location` | string |  |

## `shares`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `company_id` | integer | not null, indexed |
| `num_shares` | integer | not null |

## `watchlist`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `company_id` | integer | not null, indexed |
