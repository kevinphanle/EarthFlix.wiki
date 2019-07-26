# Frontend Routes

Our components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`.

* `/`
    * `splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `UserForm`
* `/browse`
    * `ShowIndex`
        * `ShowRows`
            * `ShowItem`
* `/show/:showId`
    * `Show`
* `/movie/:movieId`
    * `Movie`
* `/watch/:videoId`
    * `Video`
* `/browse/genres/:genreId`
    * `GenreIndex`
        * `ShowRows`
            * `ShowItem`
* `/search`
   * `SearchIndex`
       * `ShowRows`
            * `ShowItem`