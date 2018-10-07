### This is the component hierarchy:

* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`
 ---
### The following routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`.
* `/`
  * `Splash`
---
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
---
* `/listings`
  * `ListingIndex`
    * `ListingIndexItem`
         - returns relevant listings (filtered by location and date-range in `data`/`params`)
* `/listings/new`
  * `ListingForm`
* `/listings/:listingId`
  * `ListingShow`
    * `ReviewIndex`
      * `ReviewIndexItem`
* `/listings/:listingId/edit`
   * `ListingForm`
---
* `/bookings/new`
  * `BookingForm`
* `/bookings/:bookingId`
  * `BookingShow`
* `/bookings/:bookingId/edit`
   * `BookingForm`
---
* `/users/:userId`
  * `ProfileComponent`
    * `BookingIndex`
      * `BookingIndexItem`
          - Logged-in users can see all of their reservations
    * `ListingIndex`
      * `ListingIndexItem`
          * Logged-in users can see all of their listings
    * `ReviewIndex`
      * `ReviewIndexItem`
          - Users' reviews are publicly viewable on their profiles