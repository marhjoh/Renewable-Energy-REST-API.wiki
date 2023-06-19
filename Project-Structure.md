This is the project structure: <br>


```
assignment-2
├─ .git
├─ .gitignore
├─ Dockerfile
├─ cmd
│  └─ main.go
├─ compose.yml
├─ db
│  ├─ db.go
│  └─ db_test.go
├─ go.mod
├─ go.sum
├─ internal
│  ├─ constants
│  │  ├─ constants.go
│  │  └─ endpointQueries.go
│  ├─ res
│  │  ├─ current.json
│  │  ├─ history.json
│  │  ├─ norwayCountry.json
│  │  └─ renewable-share-energy.csv
│  ├─ utility
│  │  ├─ apiRetrieval.go
│  │  ├─ checkRequest.go
│  │  ├─ checkRequest_test.go
│  │  ├─ countryConvertion.go
│  │  ├─ countryConvertion_test.go
│  │  ├─ encodeOutput.go
│  │  ├─ helper_functions.go
│  │  ├─ helper_functions_test.go
│  │  ├─ readFromFile.go
│  │  ├─ readFromFile_test.go
│  │  ├─ sortList.go
│  │  ├─ sortList_test.go
│  │  ├─ urlHandler.go
│  │  └─ urlHandler_test.go
│  └─ webserver
│     ├─ cache
│     │  ├─ countryCache.go
│     │  └─ countryCache_test.go
│     ├─ handlers
│     │  ├─ current.go
│     │  ├─ current_test.go
│     │  ├─ default.go
│     │  ├─ default_test.go
│     │  ├─ helperHandler.go
│     │  ├─ helperHandler_test.go
│     │  ├─ history.go
│     │  ├─ history_test.go
│     │  ├─ notifications.go
│     │  ├─ notifications_test.go
│     │  ├─ status.go
│     │  └─ status_test.go
│     ├─ init.go
│     ├─ mock
│     │  └─ stub.go
│     ├─ structs
│     │  └─ structs.go
│     └─ uptime
│        ├─ uptime.go
│        └─ uptime_test.go
├─ readme.md
└─ templates
   ├─ default.html
   └─ style.css

```