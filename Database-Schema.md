[user]
| id              | integer | not null, primary key |
|-----------------|---------|-----------------------|
| username        | string  | not null              |
| password digest | string  | not null              |
| session token   | string  | not null              |
| name            | string  | not null              |
| address         | string  | not null              |
| phone number    | integer | not null              |


[category]
| id   | integer | not null, primary key |
|------|---------|-----------------------|
| name | string  | not null              |


[responses]
| id      | integer | not null, primary key |
|---------|---------|-----------------------|
| user_id | integer | not null              |
| item_id | integer | not null              |


[items]
| id          | integer | not null, primary key |
|-------------|---------|-----------------------|
| name        | string  | not null              |
| price       | integer | not null              |
| number_left | integer | not null              |


[cart]
| id                 | integer | not null, primary key |
|--------------------|---------|-----------------------|
| name               | string  | not null              |
| price_of_each_item | integer | not null              |
| total price        | integer | not null              |
| user_id            | integer | not null              |
| item_id            | integer | not null              |