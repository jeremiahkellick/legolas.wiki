## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + When logged in
    + `Dashboard`
      + `PortfolioGraph`
      + `Watchlist`
        + `WatchlistItem`
  + When logged out
    + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/stocks/:symbol`
  + `StockGraph`
  + `StockSidebar`
    + `StockInfo`
    + `StockForms`
      + `StockBuyForm`
      + `StockSellForm`