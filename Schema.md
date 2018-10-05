## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
--- 

## `listings`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`title  `         | string    | not null, indexed
`description`     | text      | 
`location`        | string    | not null, indexed
`price`           | integer   | not null, indexed
`owner_id`        | integer   | not null, indexed(?), foreign key
- should `location` reference city, state, and country - how should it be formatted?
- should `price` refer to the price per night?
--- 

## `bookings`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`listing_id  `    | integer   | not null, indexed, foreign key
`guest_id`        | integer   | not null, indexed, foreign key
`arrival_date`    | date(?)   | not null, unique to each listing
`departure_date`  | date(?)   | not null, unique to each listing
- how should `date` be formatted? should there be a separate column for both arrival and departure date?
--- 

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`body  `        | text      | not null
`user_id`       | integer   | not null, indexed, foreign key
`listing_id`    | integer   | not null, indexed, foreign key
--- 