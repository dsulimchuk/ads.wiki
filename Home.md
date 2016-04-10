#Welcome to the ads wiki!
This project is created with goal to learn several technologies:
* Spring Boot
* Spring Security
* Spring Data


## Ads HL specification
### Backend URL
* all controllers published on /api
* repositories published on /api/repo


### Roles
there is 2 roles - USER & ADMIN
* USER can create and delete only his ads
* ADMIN can do anything with ads and references (create, delete, edit)
* any other visitors can only see ads 

### Repositories specs
visitors without role & with  USER role can issue only GET requests for ads and references

for all repositories HATEOAS format is used.
names for references are:
* /countries
* /regions
* /cities
* /locations

### Users
* user can register via sending post request to /api/login/register
body format: {"pass":"pass","name":"nick","phones":[{"phoneCode":"812","phoneNumber":"7773434","memo":null}],"login":"nick256"}

* user can login via /login