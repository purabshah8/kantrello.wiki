## Frontend Routes

Components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)



The following routes, defined in `App`, will render components below `NavBar`

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/boards`
  * `BoardIndex`
  * `BoardForm`

* `/boards/:id`
  * `ListIndex`
    * `ListItem`
      * `CardIndex`
        * `CardItem`
      * `CardForm`
  * `ListForm`

* `/cards/:id`
  * `CardDetail`
    * `CommentIndex`
      * `CommentItem`
    * `CommentForm`
