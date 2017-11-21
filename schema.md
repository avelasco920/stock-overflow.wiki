# Database Schema
## `User`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null |
| `contact_number` | string |  |
| `stocks_value` | integer | not null |
| `cash_value` | integer | not null |
| `portfolio_value` | integer | not null |
| `img_url` | string |  |

## `Company`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `symbol` | string | not null, indexed |
| `market_price` | integer | not null |
| `biography` | text | not null |
| `ceo` | string | not null |
| `founding_year` | integer | not null |
| `employees` | integer | not null |
| `location` | string | not null |

## `Stock`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `company_id` | integer | not null, indexed |
| `num_shares` | integer | not null |

## `Watchlist`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed |
| `company_id` | integer | not null, indexed |

## `NewsArticle`
| **column name** | **data type** | **details** |
|:-----------:|-----------|:-------:|
| `id` | integer | not null, primary key |
| `publisher` | string | not null, indexed |
| `title` | string | not null |
| `body` | text | not null |
| `publish_date` | datetime | not null |
| `img_url` | string | not null |
| `source` | string | not null |