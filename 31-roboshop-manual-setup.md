* Follow this document for the roboshop manual setup : https://github.com/DevSecopsWithAWS-26S1/ibm-roboshop-setup

## Monogdb :
* it is nosql server . In our roboshop it is used store the catalogue data 

## Catalogue :
* Catalogue is backend service that reads data from mongodb and visuliaze in the UI(frontend)
* it is developed on nodejs . package.json wil have all required dependencies for your code build 
* npm install 


## fronetend :
* For frontend we used nginx and configured the reverse proxy routing 

## Redis :
* redis is in-memory cache server.


## User 
* The User service handles registration and login data.

## cart :

* The Cart service keeps active shopping sessions and reads product information from Catalogue.

