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
* `/watch/(??:show_id??)/:video_id`
    * `Video`
* `/browse/genres/:genre_id`
    * `GenreIndex`
        * `ShowRows`
            * `ShowItem`
* `/search`
   * `SearchIndex`
       * `ShowRows`
            * `ShowItem`