tables designed for Pinterest clone project

## Users
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
username         | string    | not null, unique
email            | string    | not null, unique
password_digest  | string    | not null
session_token    | string    | not null, unique