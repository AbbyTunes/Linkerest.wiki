tables designed for Pinterest clone project

## `Users`
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`username`       | string    | not null, unique
`email`          | string    | not null, unique
`password_digest`| string    | not null
`session_token`  | string    | not null, unique

## `Boards`
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`author_id`      | integer   | not null
`title`          | string    | not null
`description`    | text      | 
`is_private`     | boolean   | not null
`topic`          | string    | 

## `Pins` (with image)
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`author_id`      | integer   | not null
`title`          | string    | not null
`description`    | string    | 
`link`           | string    | not null

## `Notifications` (with image)
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`user_id`        | integer   | not null
`body`           | text      | not null

## `BoardsPins`
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`board_id`       | integer   | not null
`pin_id`         | integer   | not null

## `FollowUsers`
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`follower_id`    | integer   | not null
`followee_id`    | integer   | not null

## `FollowBoards` (bonus)
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`user_id`        | integer   | not null
`board_id`       | integer   | not null

## `Topics` (bonus, with image)
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`name`           | string    | not null

## `FollowTopics` (bonus)
column name      | data type | details
-----------------|-----------|-----------------------
`id`             | integer   | not null, primary key
`user_id`        | integer   | not null
`topic_id`       | integer   | not null

## Images (Removed - store in frontend)
## NotificationsImages (Removed)