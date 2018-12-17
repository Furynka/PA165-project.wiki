For testing we used [postman](https://www.getpostman.com/) app and Chrome debugger

 PATH    | TYPE           
-------- | --------------- 
 `/pa165/rest/persons/all`| GET  
 `/pa165/rest/persons/authenticate`| PUT
 `/pa165/rest/persons/register`| POST
 `/pa165/rest/persons/delete/{id}`| DELETE
 `/pa165/rest/persons/findPerson/id/{id}`| GET
 `/pa165/rest/persons/findPerson/email/?encodedEmail=x`| GET
 `/pa165/rest/persons/changePassword`| POST
 `/pa165/rest/persons/update`| POST
||||
| `/pa165/rest/areas`                   | GET    | Get all areas    |
| `/pa165/rest/areas/{id}`              | PUT    | Update area      |
| `/pa165/rest/areas/{id}`              | DELETE | Delete area      |
| `/pa165/rest/areas/create`            | POST   | Create area      |
| `/pa165/rest/areas/{id}`              | GET    | Get area by id   |
| `/pa165/rest/areas/findByName/{name}` | GET    | Get area by name |
|||
| `/pa165/rest/monsters`                   | GET    |
| `/pa165/rest/monsters/{id}`              | GET    |
| `/pa165/rest/monsters/create`            | POST   |
| `/pa165/rest/monsters/update/{id}`        | POST   |
| `/pa165/rest/monsters/{id}`              | DELETE |
| `/pa165/rest/monsters/strongestMonster`  | GET    |
| `/pa165/rest/monsters/monstersFromSameArea` | POST  |
|||
| `/pa165/rest/weapons`                   | GET    | Get all weapons    |
| `/pa165/rest/weapons/{id}`              | PUT    | Update weapon      |
| `/pa165/rest/weapons/{id}`              | DELETE | Delete weapon      |
| `/pa165/rest/weapons`            | POST   | Create weapon      |
| `/pa165/rest/weapons/{id}`              | GET    | Get weapon by id   |
| `/pa165/rest/weapons/by_name/{name}` | GET    | Get weapon by name |