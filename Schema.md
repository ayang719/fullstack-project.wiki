## Users
| Column name     | Data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, unique          |
| name            | string    | not null, indexed         |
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
| caption     | string    |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Tags
| Column name | Data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key           |
| label       | string    | not null              |
| business_id | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |