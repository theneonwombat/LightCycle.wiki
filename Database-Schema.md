# Database Schema

## `players`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`playername`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `playername, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

***

## `routes`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`pins`|string|not null|
|`total_distance`|integer|not null|
|`elevation`|integer|not null|
|`player_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `player_id`

***

## `games`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`title`|string|not null|
|`description`|string| |
|`type`|string|not null|
|`duration`|integer|not null|
|`route_id`|integer|not null, foreign key|
|`player_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `player_id`
* index on `route_id`