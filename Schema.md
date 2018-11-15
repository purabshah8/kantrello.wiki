# Database Schema
## `users`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`email`          | string  |not null, indexed, unique|
|`username`       | string  |not null, indexed, unique|
|`name`           | string  |not null                 |
|`initials`       | string  |not null                 |
|`bio`            | string  |           	      |
|`avatar_url`     | string  |           	      |
|`password_digest`| string  |not null    	      |
|`session_token`  | string  |not null, indexed, unique|
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* index on `email, unique: true`
* index on `username, unique: true`
* index on `session_token, unique: true`

## `boards`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`title`          | string  |not null                 |
|`starred`        | boolean |not null                 |
|`owner_id`       | integer |not null, indexed        |
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* `owner_id` references `users`
* index on `owner_id`

## `lists`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`title`          | string  |not null                 |
|`board_id`       | integer |not null, indexed        |
|`position`       | integer |not null                 |
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* `board_id` references `board`
* index on `board_id`
* index on `[:board_id, :position], unique: true`

## `cards`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`title`          | string  |not null                 |
|`description`    | text    |                         |
|`list_id`        | integer |not null, indexed        |
|`position`       | integer |not null                 |
|`due_date`       |datetime |            	      |
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* `list_id` references `list`
* index on `list_id`
* index on `[:list_id, :position], unique: true`

## `board_shares`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`board_id`       | integer |not null, indexed        |
|`user_id`        | integer |not null, indexed        |
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* `board_id` references `board`
* `user_id` references `user`
* index on `board_id`
* index on `user_id`

## `comments`
|column name      |data type|       details           |
|-----------------|:-------:|-------------------------|
|`id`             | integer |not null, primary key    |
|`commenter_id`   | integer |not null, indexed        |
|`card_id`        | integer |not null, indexed        |
|`body`           | text    |not null                 |
|`created_at`     |datetime |not null   	      |
|`updated_at`     |datetime |not null          	      |
* `commenter_id` references `user`
* `card_id` references `card`
* index on `commenter_id`
* index on `card_id`