This endpoint retrieves all elements from renewable-share-energy. When no query is passed it will return the mean of all
data based on each country. 
<u> Functionality of history endpoint: </u> <br>
* Search for specific countries based on country code and name. 
* Allows for searching for specific years.
* Allows for searching to, from and between specific years.
* Sort by percentage and alphabetically, both descending and ascending. 
* Calculating the mean of a country.

The endpoint uses a file: "renewable-share-energy.csv" and REST Countries API, which is retrieved from: http://129.241.150.113:8080/v3.1.
The file contains historical data from each countries' share of renewable sources.

<br>

# Request
```
REQUEST: GET
PATH: /energy/v1/renewables/history/{country?}{?begin=year?}{?end=year?}{?mean=bool?}{?sortbyvalue=bool?}
```
When you use this endpoint with no parameters or queries, it will print the mean of all historical entries for each country.
The data is retrieved from renewable share energy.

`{country?}` is an optional parameter which could be passed to the API, which will print information about the country
as long as it is found. It could be a 3-letter country code, or country name.

`{?begin=year?}` is an optional query parameter used to filter results from a specific year. 

`{?end=year?}` is an optional query parameter used to filter results to a specific year.

`{?begin=year&end=year?}` using both begin and end it will return results between the years written.

`{?mean=bool?}` is an optional query parameter, which will only work in tandem with `country`, `begin` or `end`. It 
calculates the mean of the elements returned. This is done if no queries is presented.

`{?sortbyvalue=bool?}` is an optional query parameter which will sort the results by percentage.

`{?sortalphabetically=bool?}` is an optional query parameter which sorts the results alphabetically.

`{?descending=bool?}` is an optional query parameter which is dependent on the other sorting queries. When used it will sort descending instead.

The endpoint only supports GET requests.

<br>

# Response
Content type: `application/json`

Status codes:
* 200: Success, everything works as intended.
* 400: Bad request, error in the request. For example no country matching search parameter.
* 404: Not found, for example did not find country code based on search.
* 405: Method not allowed, writing invalid value in query. Example: ?query=notSupposedToBeLikeThis.
* 411: Length required, need more information to work.
* 500: Internal server error, error due to the server. For example, faulty file reading.
* 501: Not implemented, function is not implemented.

Body:
```
{
	"Name":       "country_name",               (string)
	"IsoCode":    "country_code",               (string)
	"Year"        "year_recorded",              (int)
	"Percentage": "percentage_of_renewables"    (float64)
}
```

# Example request & response

Request sent: `/energy/v1/renewables/history/sverige?mean=true`

Response:
```json
[
    {
        "name": "Sweden",
        "isoCode": "SWE",
        "percentage": 33.970860684210535
    }
]
```

Request sent: `/energy/v1/renewables/history/nor?begin=2011&end=2014&sortbyvalue=true`

Response:
```json
[
{
"name": "Norway",
"isoCode": "NOR",
"year": 2012,
"percentage": 70.095116
},
{
"name": "Norway",
"isoCode": "NOR",
"year": 2014,
"percentage": 68.88728
},
{
"name": "Norway",
"isoCode": "NOR",
"year": 2013,
"percentage": 67.50864
},
{
"name": "Norway",
"isoCode": "NOR",
"year": 2011,
"percentage": 66.30012
}
]
```