This endpoint retrieves the elements of the latest year currently available. The newest data in renewable-share-energy
is from 2021, and is therefore the current year of this project.

<u>Features of this endpoint:</u> <br>
* Search for country by name and country code.
* Add-on to get neighbouring countries.
* Cache for reducing amount of calls to countries API.
* Sorting of results.

The endpoint uses a file: "renewable-share-energy.csv" and REST Countries API, which is retrieved from: http://129.241.150.113:8080/v3.1.
The file contains historical data from each countries' share of renewable sources.

# Request
```
Method: GET
Path: /energy/v1/renewables/current/{country?}{?neighbours=bool?}{sortbyvalue/sortalphabetically=bool?, descending=bool?}
```
Using no extra parameters will print all countries of the year=2021, to the client. The year found is based on the
highest year found in the csv file.

`{country?}` is an optional parameter which could be passed to the API, which will print information about the country 
as long as it is found. It could be a 3-letter country code, or country name.

`{?neighbours=bool?}` is an optional query parameter which will print information about the neighbouring countries of the
country passed. It therefore, dependent on the optional parameter: `country`.

`{?sortbyvalue=bool?}` is an optional query parameter which will sort the results by percentage.

`{?sortalphabetically=bool?}` is an optional query parameter which sorts the results alphabetically.

`{?descending=bool?}` is an optional query parameter which is dependent on the other sorting queries. When used it will sort descending instead.

The endpoint only supports GET requests.

<br>

# Response
Content type: `application/json`

Status codes:
* 200: Success, everything works as intended.
* 400: Bad request, error in the request. For example sent a number when it should have been a string.
* 404: Not found, for example did not find country code based on search.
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

<br>

# Example request & response

Request sent: `/energy/v1/renewables/current/swe`
Response:
```json
{
        "name": "Sweden",
        "isoCode": "SWE",
        "year": 2021,
        "percentage": 50.924007
}
```

Request sent: `/energy/v1/renewables/current/norway?neighbours=true`
Response:
```json
[
  {
    "name": "Norway",
    "isoCode": "NOR",
    "year": 2021,
    "percentage": 71.558365
  },
  {
    "name": "Finland",
    "isoCode": "FIN",
    "year": 2021,
    "percentage": 34.61129
  },
  {
    "name": "Sweden",
    "isoCode": "SWE",
    "year": 2021,
    "percentage": 50.924007
  },
  {
    "name": "Russia",
    "isoCode": "RUS",
    "year": 2021,
    "percentage": 6.6202893
  }
]
```