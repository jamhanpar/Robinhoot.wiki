## Components will be organized in the following structure:
- Root
    - App
        - NavBar
            - Logo
            - SearchBar
            - MenuIndex
        - (main component goes here)


* /
    - Home
* /login
    - SessionForm
* /signup
    - SessionForm
* /dashboard
    - DashboardContainer
        - DashboardComponent
        - SectorsContainer
            - SectorIndex
                - SectorIndexItem
        - WatchlistIndex
            - WatchlistIndexItem
        - NewsContainer
            - NewsIndex
                - NewsIndexItem
* /stock/:stockId
    - StockContainer
        - SectorIndex
        - DashboardComponent
        - CorporateContainer
            - CorporateIndex
                - CorporateIndexItem
        - SectorContainer
            - SectorIndex
                - SectorIndexItem
    - TradeContainer
        - TradeForm
* /
    
