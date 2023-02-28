# User test API

This is a sample User Test API

 This API uses a in-memory database H2 to persist the data of an user, that have:
    
     - Name
     - Email
     - Password 
     - An a list of phones
     
    You can modify the user an simulate a login 

### API achitecture

![API architecure](https://github.com/JavierVargasD/usertest/blob/master/Blank%20diagram.png)

### Swagger Spec

https://github.com/JavierVargasD/usertest/blob/master/src/main/resources/swagger.yaml

### A postman collection to test the API:

[Postman collection](https://github.com/JavierVargasD/usertest/blob/master/UserTest.postman_collection.json)

## Requirements
JDK 17+
100MB Memory

## Instalation
- In the root folder execute the command: `./gredlew clean build`
- with the generate jar run the command: `java -jar <generatedJar>`

## Test on line
The API is currently runnin in the URL: http://44.205.23.17:8080/user/

### That are the curls to excute the API: 

- Create user:

`curl --location 'http://44.205.23.17:8080/user/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "Juan Rodriguess",
    "email": "javiesr@rodriguez.org",
    "password": "hunja",
    "phones": [
        {
            "number": "12345617",
            "citycode": "1",
            "contrycode": "57"
        },
                {
            "number": "12345617",
            "citycode": "1",
            "contrycode": "57"
        }
    ]
}'`


- Get All users:
`curl --location 'http://44.205.23.17:8080/user/'`

- Get user By Id:
`curl --location -g 'http://44.205.23.17:8080/user/{id}'`

- Modify user:

`curl --location --request PUT 'http://44.205.23.17:8080/user/' \
--header 'Content-Type: application/json' \
--data-raw '{
    "id": "db80fd69-dc54-4555-ae3e-726a3a64e2d",
    "name": "Juan Rodrigu",
    "email": "juan@rodriguez.org",
    "password": "hunter2",
    "phones": [
        {
            "number": "12345617",
            "citycode": "1",
            "contrycode": "57"
        },
                {
            "number": "12345617",
            "citycode": "1",
            "contrycode": "57"
        }
    ]
}'`



- Login

`curl --location 'http://44.205.23.17:8080/user/login' \
--header 'Content-Type: application/json' \
--data-raw '{
    "email": "juan@rodriguez.org",
    "password": "hunter2"
}'`









