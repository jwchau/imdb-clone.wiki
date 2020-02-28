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
  * `loginFormContainer`
    * `SessionForm` -modal
* `/signup`
  * `loginFormContainer`
    * `New User Form` -modal
* `/movies`
  * `moviesIndexContainer`
    * `moviesIndex`
      * `movieIndexItem`
* `/movies/:id`
  * `movieItemContainer`
    * `movieItem`
      * `detailsItem`
      * `castcrewItems`
      * `reviewsIndexItem`
      * `ratingsIndexItem`
* `/reviews/:id`
  * `reviewItemContainer`
    * `reviewItem`
* `/ratings/:id`
  * `ratingItem`
* `/people`
  * `peopleIndexContainer`
    * `peopleIndex`
* `/people/:id`
  * `personItemContainer`
    * `personItem`
* `/tags`
  * `tagsIndexContainer`
    * `tagsIndex`
* `/tags/:id`
  * `moviesIndexContainer`
  * `peopleIndexContainer`