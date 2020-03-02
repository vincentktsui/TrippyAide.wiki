# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
* `/attractions`
  * `AttractionIndex`
    * `Map`
    * `AttractionItem`
* `/attractions/new`
  * `AttractionForm`
* `/attractions/:attractionId/edit`
  * `AttractionForm`
* `/attractions/:attractionId`
  * `AttractionComponent`
    * `Map`
  * `ReviewIndex`
    * `ReviewItem`
* `/hotels`
  * `HotelIndex`
    * `Map`
    * `HotelItem`
* `/hotels/new`
  * `HotelForm`
* `/hotels/:hotelId/edit`
  * `HotelForm`
* `/hotels/:hotelId`
  * `HotelComponent`
    * `Map`
  * `ReviewIndex`
    * `ReviewItem`
* `/reviews/:reviewId`
  * `ReviewItem`
