Welcome to the microservice-updater wiki!

`curl -X POST http://localhost:5000/service -H "Content-Type: application/json" -d "{\"image\": \"ngin\", \"tag\": \"latest\", \"API-KEY\": \"1234\", \"port\": \"8080:80\", \"mode\": \"dockerfile\"}"`

`curl -X GET http://localhost:5000/service/ngin -H "Content-Type: application/json" -d "{\"API-KEY\": \"1234\"}"`