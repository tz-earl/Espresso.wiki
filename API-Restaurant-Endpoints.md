Endpoints (and HTTP verbs necessary) for Espresso that have been implemented.

<h2>/restaurants - GET</h2>

List all restaurants, returning all fields for each.

No input arguments.

In all cases the returned object contains a `success` boolean property at the top-level.

Examples of returned json.

(1) The happy path returning two restaurants.

~~~~~
{
  "restaurants": [
    {
      "city": "San Francisco", 
      "date_established": "August 2020", 
      "email": null, 
      "id": 7, 
      "name": "Herbal", 
      "phone_num": "(415) 896-4839", 
      "state": "CA", 
      "street": "448 Larkin St", 
      "suite": null, 
      "website": "https://www.herbalrestaurant.com/", 
      "zip_code": "94102"
    }, 
    {
      "city": "San Francisco", 
      "date_established": "Pre 2004", 
      "email": null, 
      "id": 8, 
      "name": "Chutney", 
      "phone_num": "(415) 931-5541", 
      "state": "CA", 
      "street": "511 Jones St", 
      "suite": null, 
      "website": "https://www.chutneysanfrancisco.com/", 
      "zip_code": "94102"
    }
  ], 
  "success": true
}
~~~~~

(2) The happy path when there are no restaurants.

~~~~~
{
  "restaurants": [], 
  "success": true
}
~~~~~

(3) The sad path with an internal server error, e.g. database table does not exist.

~~~~~
{
  "error-string": "(psycopg2.errors.UndefinedTable) relation \"restaurant\" does not exist . . . . 
  "message": "Server failure: list of restaurants could not be retrieved", 
  "success": false
}
~~~~~

<h2>/restaurant/{:id} - GET<h2>

List a single restaurant. Return all of its fields.  

One input argument {:id} consisting of a positive integer that uniquely identifies the restaurant.

Examples of returned json.

(1) The happy path returning an existing restaurant.

~~~~~
{
  "restaurant": {
    "city": "San Francisco", 
    "date_established": "Pre 2004", 
    "email": null, 
    "id": 2, 
    "name": "Chutney", 
    "phone_num": "(415) 931-5541", 
    "state": "CA", 
    "street": "511 Jones St", 
    "suite": null, 
    "website": "https://www.chutneysanfrancisco.com/", 
    "zip_code": "94102"
  }, 
  "success": true
}
~~~~~

(2) The sad path for a non-existent restaurant.

~~~~~
{
  "message": "No restaurant with id 6 found", 
  "success": false
}
~~~~~

(3) The sad path for a non-integer input argument.

~~~~~
{
  "error-string": "(psycopg2.errors.InvalidTextRepresentation) invalid input syntax for integer: \"xyz\" . . . . 
  "message": "Server failure: restaurant with id number xyz could not be retrieved", 
  "success": false
}
~~~~~


