- result code reference: http://www.restapitutorial.com/httpstatuscodes.html
- create nested json: https://stackoverflow.com/questions/26705782/sending-nested-json-object-using-postman

***

**/eventList/**

pull to refresh post input format: 
```
{"max_distance"(optional):Double, "latitude": Double, "longitude": Double, "page": int, "per_page":int}
```

expected output:  "publishedList": 
```
{[{"title": EventTitle1, "ID": EventID1, "distance": distance1(km)}, {"title": EventTitle2, "ID": EventID2, "distance": distance2(km)}, .......]}   
```
```
{

	"latitude":43.64346940000221,
	"longitude":-79.3283065,
	"page":2,
	"per_page":10,
	"max_distance":5000000000
}
```

***

**/user/**

post:username(str) gender(bool) age(int) password(string?)

`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
`
201
```
{
  "userID":59aa2fb64cdde4609f98ca06",
  "status": "created"
}
```

`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
401
```
{
  "userID":"59aa2fb64cdde4609f98ca06",
  "status": "exists"
}
```

`Percys-iMac:Desktop peixizhao$ curl -X GET http://localhost:5000/users/59af2d0d4cdde479a23d03e7`

no status code
```
{
    "_id": "59af2d0d4cdde479a23d03e7", 
    "username": "xyz", 
    "gender": true, 
    "age": 22
}
```

`Percys-iMac:Desktop peixizhao$ curl  -X GET http://52.60.73.69:5000/users/59aa2f604cdde4608930b986`
404
```
{
  "status": "does not exist", 
  "userID": "59aa2f604cdde4608930b986"
}
```
***


**/login/**

get: username(str) password(str)

`Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz"}' http://localhost:5000/login/`

200
```
{
  "userID":"59af2d0d4cdde479a23d03e7",
  "password": "verified"
}
```

`Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"abc"}' http://localhost:5000/login/`

401
```
{
  "username/password": "incorrect"
}
```

***


**/event/**

preliminary: 
- POST
```
{
	"title":"FirstEvent",
	"host_id":["AES1231","2SSFS423"],
	"time":{
		"starttime":0,
		"endtime":1
	},
	"location":{
		"latitude":100.01,
		"longitude":-99.99
	},
	"headcount":{
		"min":0,
		"max":999
	},
	"payment":100.00,
	"constraint":[
		{
			"age_min":10,
			"age_max": 15,
			"gender":"True",
			"headcount":100
		},
		{
			"age_min":20,
			"age_max": 25,
			"gender":"False",
			"headcount":"100"
		}
	]
}
```
2. response: 

201
```
{
  "eventID":59aa2fb64cdde4609f98ca06",
  "status": "created"
}
```


- GET /event/event_id(String)
Response

```
{
    "state": "new",
    "title": "SeventhEvent",
    "payment": 100,
    "goinee": [],
    "location": {
        "longitude": -69.3983065,
        "latitude": 42.63946940000221
    },
    "time": {
        "starttime": 1505878676
    },
    "hosts": [
        {
            "_id": "59c0a2314cdde429f4fdc3e0",
            "username": "xyz",
            "gender": true,
            "age": 22
        }
    ],
    "headcount": {
        "min": "0"
    },
    "constraint": [
        {
            "gender": "true",
            "headcount": "100"
        },
        {
            "age_min": "20",
            "age_max": "25",
            "gender": "False",
            "headcount": "100"
        }
    ],
    "ID": "5a4c3f134cdde417e6762928"
}
```

```
{
	"title":"FirstEvent",
	"host_id":["AES1231","2SSFS423"],
	"time":{
		"starttime":0,
		"endtime":1
	},
	"location":{
		"latitude":100.01,
		"longitude":-99.99
	},
	"headcount":{
		"min":0,
		"max":999
	},
	"payment":100.00,
	"constraint":[
		{
			"age_min":10,
			"age_max": 15,
			"gender":"True",
			"headcount":100
		},
		{
			"age_min":20,
			"age_max": 25,
			"gender":"False",
			"headcount":"100"
		}
	]
}
```
2. response: 

201
```
{
  "eventID":59aa2fb64cdde4609f98ca06",
  "status": "created"
}
```