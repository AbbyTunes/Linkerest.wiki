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
topic            | string    | 

## BoardsPins
**can use through association
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
board_id         | integer   | not null
pin_id           | integer   | not null

## Pins
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
user_id          | integer   | not null
img_id           | integer   | not null
title            | string    | not null
description      | string    | 
link             | string    | not null

## Follows
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
follower_id      | integer   | not null
followee_id      | integer   | not null

## Notifications
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
user_id          | integer   | not null
body             | text      | not null

## NotificationsImages
**can use through association
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
notification_id  | integer   | not null
img_id           | integer   | not null

## Images
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
url              | url       | not null

## Topics
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
name             | string    | not null
img_id           | integer   | not null

## UserTopics
column name      | data type | details
-----------------|-----------|-----------------------
id               | integer   | not null, primary key
user_id          | integer   | not null
topic_id         | integer   | not null




