# Functional Component Hierarchy
* `Root` 
   * `App`
        * `Navbar`
        * `MainPage`

## Session
* `SessionFormContainer` + `SessionForm`
    * State: errors.login

## Business Page
* `ReviewIndexContainer` + `ReviewIndex`
    * Components
        * `ReviewIndexItem`
* `ReviewShowContainer` + `ReviewShow`
* `ReviewFormContainer` + `ReviewForm`

## Search/Filter 
* `BusinessSearchIndexContainer` + `BusinessSearchIndex` 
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