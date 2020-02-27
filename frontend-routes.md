## **Frontend Routes**
Component Order
* `Root`
  * `App`
    * `NavBar`
    * (Main component)
    * `Footer`

The following routes will render between `NavBar` and `Footer` components.
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `New User Form`
* `/movies`
  * `moviesIndex`
    *`movieIndexItem`
* `/movies/:id`
  * `movieItemContainer`
    * `movieItem`
      * `detailsItemContainer`
        * `detailsItem`
      * `castcrewItemContainer`
        * `castcrewItems`
      * `reviewsIndex`
        * `reviewsIndexItem`
      * `ratingsIndex`
        * `ratingsIndexItem`
* `/reviews/:id`
  * `reviewItemContainer`
    * `reviewItem`
* `/ratings/:id`
  * `ratingItemContainer`
    * `ratingItem`
* `/people/:id`
  * `moviesIndex`
    * `movieIndexItem`
* `/tag/:id`
  * `moviesIndex`
    * `movieIndexItem`