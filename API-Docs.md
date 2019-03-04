API usage for Facility Scoring:

## Overall Reading API's
All of the overall read API's return JSON arrays to a GET request in the following scheme:

`[ "string (name of collection)", [ { "site": "string", "score": int, "availability": int, "cleanliness": int, "lighting": int, "space": int},[••] ]]`

**/api/latest-10**
Returns the 10 latest entries to FS including all scores

**/api/top-overall-10**
Returns the 10 most highly rated entries in FS (overallScore attribute)

**/api/cleanest-10**
Returns the 10 cleanest rated entries in FS (cleanlinessScore attribute)

**/api/most-available-10**
Returns the 10 most available rated entries in FS (availabilityScore attribute)

**/api/top-lighting-10**
Returns the 10 for lighting rated entries in FS (lightingScore attribute)

**/api/most-spacious-10**
Returns the 10 most spacious rated entries in FS (spaciousScore attribute)

## Site Reading API's
All of the site read API's return JSON to a GET request

**/api/site/_sitename_**
Returns the scores associated with a site

`{
  "name": "string", 
  "overall": int, 
  "availability": int, 
  "cleanliness": int, 
  "lighting": int, 
  "space": int
}`

**/api/score/_sitename_**
Returns all scores associated with a site
`{"overall": int}`

**/api/availability/_sitename_**
Returns the availability score associated to a site
`{"availability": int}`

**/api/cleanliness/_sitename_**
Returns the cleanliness score associated to a site
`{"cleanliness": int}`

**/api/lighting/_sitename_**
Returns the lighting score associated to a site
`{"lighting": int}`

**/api/space/_sitename_**
Returns the spaciousness score associated to a site
`{"space": int}`

## Site Creation API
**POST** a JSON object to **/api/new** endpoint, accepting **Content-Type: application/json**

_Example payload:_

```
{
	"site": "string",
	"score": int(0-10),
	"availabilityScore": int(0-10),
	"cleanlinessScore": int(0-10),
	"lightingScore": int(0-10),
	"spaciousScore": int(0-10)
}
```
That returns JSON **success** after site creation or JSON **site exists** when duplicate entry is found

## Site Modification API
**PUT** a JSON object to **/api/update/_sitename_** endpoint, accepting **Content-Type: application/json**

_Example payload:_

```
{
	"score": int(0-10),
	"availabilityScore": int(0-10),
	"cleanlinessScore": int(0-10),
	"lightingScore": int(0-10),
	"spaciousScore": int(0-10)
}
```
That returns JSON **site updated** after site creation or JSON **site does not exist** when there is no record of the site in the endpoint

## Site Deletion API
**DELETE** to **/remove/_sitename_** endpoint, requiring no specific content type

That returns JSON **removed** after site creation or JSON **site does not exist** when there is no record of the site in the endpoint