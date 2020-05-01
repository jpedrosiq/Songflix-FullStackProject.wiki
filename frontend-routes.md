## Frontend Routes

Our components are organized as follows:
* `Root`
   * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

*`/`
   * `SessionForm`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/home`
   * `VideoShowIndex`
      * `VideoShowIndexItem`
* `/myList`
   * `MyListIndex`
     *`MyListIndexItem`