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
`type`            | string    | not null
`owner_id`        | integer   | not null, indexed, foreign key
`address_1`       | string    | not null
`address_2`       | string    | 
`state`           | string    | not null, indexed
`zipcode`         | string    | not null
`country`         | string    | not null, indexed
`lat`             | float     | not null
`lng`             | float     | not null
`daily_rate`      | integer   | not null, indexed
`max_guests`      | integer   | not null, indexed
`num_bathrooms`   | integer   | not null
`num_beds`        | integer   | not null
`num_bedrooms`    | integer   | not null
`num_common_spaces' | integer   | not null
`essentials`      | boolean   | not null, default: false
`essentials`      | boolean   | not null, default: false
`essentials`      | boolean   | not null, default: false
`essentials`      | boolean   | not null, default: false


- `belongs_to` `user` (the owner)
- `has_many` reviews
- `has_many` bookings
- `Listing` model should validate `type` for `inclusion in: ['Apartment', 'House', 'Secondary Unit', 'Other']`
--- 

## `bookings`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`listing_id  `    | integer   | not null, indexed, foreign key
`guest_id`        | integer   | not null, indexed, foreign key
`arrival_date`    | date      | not null, unique to each listing
`departure_date`  | date      | not null, unique to each listing
`num_guests  `    | integer   | not null
- `belongs_to` `listing`
- `belongs_to` `user` (the guest)
--- 

## `reviews`
column name     | data type | details
----------------|-----------|-----------------------
`id `           | integer   | not null, primary key
`body  `        | text      | not null
`author_id`     | integer   | not null, foreign key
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