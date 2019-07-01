## Users
| Column name     | Data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique
| first_name      | string    | not null, indexed, unique |
| last_name       | string    | not null                  |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## Businesses
| Column name | Data type | Details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| name        | string    | not null, indexed, unique |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## Reviews
| Column name | Data type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| business_id | integer   | not null, indexed, foreign key |
| body        | string    | not null                       |
| rating      | integer   | not null, between 1-5          |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Pictures
| Column name | Data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| business_id | integer   | not null, indexed, foreign key |
| poster_id   | integer   | not null, indexed, foreign key |
| image_url   | string    | not null, unique               |
| caption     | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
