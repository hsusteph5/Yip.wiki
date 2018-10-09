## Frontend Routes
Components are organized: 
* `Root`
    * `App` 
        * `NavBar`
        * (components are rendered here)
        * `Footer`

The following routes, defined in `App`, will render these components
* / 
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/businesses` renders all relevant businesses
    * `BusinessIndex` 
        *  `BusinessIndexItem`
* `/businesses/:id`
    * `BusinessComponent` 
    * `BusinessCategoriesComponent`
    * `ReviewComponent` 
* `/business/:businessId/reviews/new`
    * ReviewForm
* `/reviews/:reviewId/edit`
    * ReviewForm