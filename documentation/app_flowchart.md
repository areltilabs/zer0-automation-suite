flowchart TD
    Start[Start]
    Login[User Login]
    Dashboard[Secure Dashboard]
    ScanPage[Scan Page]
    AlertsPage[Alerts Page]
    AutomationsPage[Automations Page]
    Marketplace[Builder Marketplace]
    ScoreAPI[Score API]
    AlertsAPI[Alerts API]
    AutomationsAPI[Automations API]
    DataFetcher[Data Fetcher Service]
    Scoring[Scoring Service]
    AlertsEngine[Alerts Engine]
    AutomationEngine[Automation Engine]
    Database[Database]

    Start --> Login
    Login --> Dashboard
    Dashboard --> ScanPage
    Dashboard --> AlertsPage
    Dashboard --> AutomationsPage
    Dashboard --> Marketplace
    ScanPage --> ScoreAPI
    ScoreAPI --> DataFetcher
    DataFetcher --> Scoring
    Scoring --> Dashboard
    AlertsPage --> AlertsAPI
    AlertsAPI --> AlertsEngine
    AlertsEngine --> Database
    AutomationsPage --> AutomationsAPI
    AutomationsAPI --> AutomationEngine
    AutomationEngine --> Database
    Marketplace --> AutomationsPage