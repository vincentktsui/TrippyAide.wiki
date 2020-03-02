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
    * `AttractionItem`
* `/attractions/new`
  * `AttractionForm`
* `/attractions/:attractionId/edit`
  * `AttractionForm`
* `/attractions/:attractionId`
  * `AttractionComponent`
  * `ReviewIndex`
    * `ReviewItem`
* `/hotels`
  * `HotelIndex`
    * `HotelItem`
* `/hotels/new`
  * `HotelForm`
* `/hotels/:hotelId/edit`
  * `HotelForm`
* `/hotels/:hotelId`
  * `HotelComponent`
  * `ReviewIndex`
    * `ReviewItem`
* `/reviews/:reviewId`
  * `ReviewItem`
