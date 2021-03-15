# Postgres Database Schema

## `players`

|column name|data type|details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

***

## `routes`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`total_distance`|integer|not null|
|`player_id`|integer|not null, indexed, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `player_id`

***

## `workouts`

|Column Name|Data Type|Details|
|-----------|---------|-------|
|`id`|integer|not null, primary key|
|`duration`|integer|not null|
|`type`|string|not null|
|`route_id`|integer|not null, foreign key|
|`player_id`|integer|not null, foreign key|
|`title`|string|not null|
|`date_completed`|datetime|not null|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `player_id`
* index on `route_id`