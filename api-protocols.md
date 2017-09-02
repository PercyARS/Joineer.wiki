result code reference: http://www.restapitutorial.com/httpstatuscodes.html


**/user/**

post:username(str) gender(bool) age(int) password(string?)

`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
`

{
  "59aa2ca24cdde46038103371": "created"
}


`
Percys-iMac:Joineer peixizhao$ curl -H "Content-Type: application/json" -X POST -d '{"username":"xyz","password":"xyz","gender":"True","age":"22"}' http://localhost:5000/users/
`

{
  "xyz": "exists"
}