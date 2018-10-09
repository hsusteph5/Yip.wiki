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
    * SessionForm
* `/signup`
    * SessionForm
* `/businesses/:id`
    * `BusinessComponent` 
    * `TagAssociatedBusinessComponent`
    * `ReviewComponent` 
* `/reviews/new`
    * ReviewForm
* `/reviews/:reviewId/edit`
    * ReviewForm
* `/api/tags/:id` 
    * `TagComponent`
    * `BusinessIndex`
        *  `BusinessIndexItem`
* `/api/tags/:businesses/:businessId


* `/businesses/:businessId` - Business show page
    * `BusinessIndex`
        *  `BusinessIndexItem`
