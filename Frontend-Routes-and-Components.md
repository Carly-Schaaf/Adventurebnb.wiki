This is the component hierarchy:

* `Root`
   * `App`
      * `NavBar`
      * (main component goes here)
      * `Footer`
 
The following routes will be defined in `App`. Their corresponding components will be rendered between `NavBar` and `Footer`.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/listings`
  * `ListingIndex`
    * `ListingIndexItem`
         * This will be an index page for listings filtered by location and date. Since I'm guessing my route will need a wildcard for location and date, will this be more like a show page rather than an index page?
* `/listings/new`
  * `ListingForm`
* `/bookings/new`
  * `BookingForm`
* `/listings/:listingId`
  * `ListingShow`
    * `ReviewIndex`
      * `ReviewIndexItem`
* `/users/:userId`
  * `ProfileComponent`
    * `BookingIndex`
      * `BookingIndexItem`
          * Logged-in users can see all of their reservations
    * `ListingIndex`
      * `ListingIndexItem`
          * Logged-in users can see all of their listings
    * `ReviewIndex`
      * `ReviewIndexItem`
          * Users' reviews are publicly viewable on their profiles