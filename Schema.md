## `users`

| column name     | data type | details                   | description                 |
|-----------------|-----------|---------------------------|-----------------------------|
| id              | integer   | not null, primary key     | User's unique id            |
| first_name      | string    | not null                  | User's first name           |
| last_name       | string    | not null                  | User's last name            |
| username        | string    | not null, indexed, unique | User's username             |
| email           | string    | not null, indexed, unique | User's email                |
| password_digest | string    | not null                  | User's encrypted password   |
| session_token   | string    | not null, indexed, unique | User's unique session token |
| balance         | float     | not null                  | User's current balance      |
| created_at      | datetime  | not null                  | Automatic timestamp         |
| updated_at      | datetime  | not null                  | Automatic timestamp         |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `stocks`
| column name          | data type | details                   | description                                      |
|----------------------|-----------|---------------------------|--------------------------------------------------|
| id                   | integer   | not null, primary key     | Stock internal ID                                |
| name                 | string    | not null                  | Stock name                                       |
| ticker               | string    | not null, indexed, unique | Stock ticker symbol                              |
| price                | float     | not null                  | Stock price                                      |
| ceo                  | string    | not null                  | Name of CEO                                      |
| employees            | integer   | not null                  | # of employees working at the company            |
| headquarters         | string    | not null                  | Location of corporate headquarter                |
| founded_yr           | integer   | not null                  | Year the company was founded                     |
| mkt_cap              | integer   | not null                  | Market cap of the company                        |
| price-earnings-ratio | float     | not null                  | Price-earnings ratio                             |
| dividend_yld         | float     | not null                  | Quarterly Dividend Yield                         |
| avg_vol              | integer   | not null                  | Average volume traded for the week               |
| description          | string    | not null                  | Description of the company and what they do      |
| sectors              | string    | not null                  | A string of relevant sectors separated by commas |
| created_at           | datetime  | not null                  | Automatic timestamp                              |
| updated_at           | datetime  | not null                  | Automatic timestamp                              |

* index on `ticker, unique: true`

## `trading log`