tables designed for Pinterest clone project

## Users
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
username         | string    | not null, unique
email            | string    | not null, unique
password_digest  | string    | not null
session_token    | string    | not null, unique

## Boards
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
user_id          | integer   | not null
title            | string    | not null
description      | text      | 
is_private       | boolean   | not null
category         | string    | 

## Pins
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
user_id          | integer   | not null
img_id           | integer   | not null
title            | string    | not null
description      | string    | 
link             | string    | not null



