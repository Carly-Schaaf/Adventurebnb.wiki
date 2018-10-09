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
`wifi`            | boolean   | not null, default: false
`shampoo`         | boolean   | not null, default: false
`clothing_storage`| boolean   | not null, default: false
`tv`              | boolean   | not null, default: false
`heat`            | boolean   | not null, default: false
`air_conditioning`| boolean   | not null, default: false
`breakfast_coffee_tea`| boolean   | not null, default: false
`desk`            | boolean   | not null, default: false
`fireplace`       | boolean   | not null, default: false
`iron`            | boolean   | not null, default: false
`hair_dryer`      | boolean   | not null, default: false
`pets`            | boolean   | not null, default: false
`private_entrance` | boolean   | not null, default: false
`smoke_detector`  | boolean   | not null, default: false
`carbon_monoxide_detector`| boolean   | not null, default: false
`first_aid`       | boolean   | not null, default: false
`safety_card`     | boolean   | not null, default: false
`fire_extinguisher`| boolean  | not null, default: false
`bedroom_lock`    | boolean   | not null, default: false

- `belongs_to` `user` (the owner)
- `has_many` reviews
- `has_many` bookings
- `Listing` model should validate `type` column for `inclusion in: ['Apartment', 'House', 'Secondary Unit', 'Other']`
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