result code reference: http://www.restapitutorial.com/httpstatuscodes.html


***

**/user/**

post:username(str) gender(bool) age(int) password(string?)

`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
`

{
  "userID":59aa2fb64cdde4609f98ca06","status": "created"
}


`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
`

{
  "userID":"59aa2fb64cdde4609f98ca06","status": "exists"
}


`Percys-iMac:Desktop peixizhao$ curl -X GET http://localhost:5000/users/59af2d0d4cdde479a23d03e7`

{"_id": "59af2d0d4cdde479a23d03e7", "username": "xyz", "gender": true, "age": 22}


`Percys-iMac:Desktop peixizhao$ curl  -X GET http://52.60.73.69:5000/users/59aa2f604cdde4608930b986`

{
  "status": "does not exist", 
  "userID": "59aa2f604cdde4608930b986"
}

***


**/login/**

get: username(str) password(str)

`Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz"}' http://localhost:5000/login/`

{
  "userID":"59af2d0d4cdde479a23d03e7","password": "verified"
}

`Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"abc"}' http://localhost:5000/login/`

{
  "username/password": "incorrect"
}


***


**/events/**
