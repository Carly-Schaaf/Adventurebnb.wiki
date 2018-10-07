## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`username  `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
- `has_many` listings
- `has_many` bookings
- `has_many` reviews (as a host `through` listings)
- `has_many` authored reviews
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
`max_guests`      | integer   | not null, indexed
- `belongs_to` `user`
- `has_many` reviews
- `has_many` bookings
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
`num_guests  `    | integer   | not null
- `belongs_to` `listing`
- `belongs_to` `user` (the guest)
- how should `date` be formatted? should there be a separate column for both arrival and departure date?
--- 

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`body  `        | text      | not null
`author_id`       | integer   | not null, indexed, foreign key
`listing_id`    | integer   | not null, indexed, foreign key
`accuracy  `    | integer   | not null
`communication `| integer   | not null
`cleanliness  ` | integer   | not null
`location  `    | integer   | not null
`check-in  `    | integer   | not null
`value  `       | integer   | not null
- `belongs_to` `user` (the author)
- `belongs_to` `listing`
- the last 6 columns will be numerical ratings on a scale of 1-5, represented by stars
--- 