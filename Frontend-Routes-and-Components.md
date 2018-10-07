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
       * This will be an index page for listings filtered by location and date. Will this be more like a show page rather than an index page? Since I'm guessing I will need to include in my route a wildcard for location and date.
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
    * `ListingIndex`
      * `ListingIndexItem`
        * (Logged-in users can see all of their reservations & listings)
    * `ReviewIndex`
      * `ReviewIndexItem`
        * (Users' reviews are publicly viewable on their profiles)