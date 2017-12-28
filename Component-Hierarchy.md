# Functional Component Hierarchy
* `Root` 
   * `App`
        * `Navbar`
        * `MainPage`

## Session
* `SessionFormContainer` + `SessionForm`
    * Route: `/#/login` & `/#/signup`
    * State: errors.login

## Business Page
* `ReviewIndexContainer` + `ReviewIndex`
    * Route: `/#/businesses/:id` 
    * Components
        * `ReviewIndexItem`
* `ReviewShowContainer` + `ReviewShow`
    * Route: `/#/reviews/:id`
* `ReviewFormContainer` + `ReviewForm`
    * Route `/#/reviews/:id/new` 

## Search/Filter 
* `BusinessSearchIndexContainer` + `BusinessSearchIndex` 
    * Route: `/#/businesses`
    * Components:
         * `BusinessSearchIndexItem`
* `FilterSearchContainer` + `FilterSearchIndex`


## Map
* `MapSearchContainer` + `MapSearchIndex`
    * Components
        * `MapSearchIndex`

## NavBar
* Components:
    * `BusinessSearchIndexContainer` + `BusinessSearchIndex`
    * `SessionButtonsContainer` + `SessionButtons`

 
## Dashboard/Profile 
* `ReviewIndexContainer`/`ProfileIndexContainer`
    * `ReviewIndexItem`