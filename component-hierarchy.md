# React Component Hierarchy

## Functional Component Hierarchy
* `Root`
    * `LoginPage`
    * `SignupPage`
    * `App`
        * `NavBar`
            * `SearchBar`
        * `Content`
            * `HomePage`
            * `CompanyPage`
            * `AccountPage`
        * `Footer`

## Session and User Forms:
* `LoginPage`
    * Components:
        * `SessionFormContainer` + `SessionForm`
    * Route: /#/login
    * State: errors.login
* `LoginPage`
    * Components:
        * `UserFormContainer` + `UserForm`
    * Route: /#/signup
    * State: errors.signup

## NavBar
* `NavBar`
    * Components: 
        * `SearchBarContainer` + `SearchBar`
    * State: `session`

## HomePage
* `MainContent`
    * Components:
        * `Chart` + `ChartContainer`
            * State: 
        * `NewsIndexContainer` + `NewsIndex`
            * `NewsIndexItem`
* `SideBar`
    * Components:
        * `StockIndexContainer` + `StockIndex`
            * State: 
        * `WatchListContainer` + `WatchList`
            * State: `watchedCompanies`

## CompanyPage
* `MainContent`
    * Components:
        * `ChartContainer` + `Chart`
            * State: 
        * `AboutCompanyContainer` + `AboutCompany`
            * State:
* `SideBar`
    * `TradeForm` + `TradeFormContainer`
        * State:

## AccountPage
* `PortfolioContainer` + `Portfolio`
    * Components:
        * `Chart`
    * State: `session`
* `AccountFormContainer` + `AccountForm`
    * State: `session`
