Welcome to the ItineraryRecommender wiki!

### BUILD:
1. Download XXAMP or another server solution of your choice: [https://www.apachefriends.org/download.html]
2. Create a phpmyadmin account and create a data base using the db.sql file under app/resources.
3. Ensure your servers are running and interacting correctly with your database, you will likely need to customize your configuration.
4. Clone this repository using the command: $ git clone https://github.com/ChrisHemstock/ItineraryRecommender
5. You may need to also download composer and install the required packages.

### RUN:
Go to localhost:8080 (or however you configured) and route to the project path!

### TEST:
Utilize selenium and unit testing. 

#### Unit Testing
Set up before you can run:

Php:
1. Run `$ composer require --dev phpunit/phpunit` in the project directory.
2. Run `$ composer dump-autoload -o`
3. You will also need to create a new database with the triprecommendertest.sql file in app/resources.

JS:
1. Run `$ npm i --save-dev jest`

Run Tests:
1. `$ ./vendor/bin/phpunit` for php tests
2. `$ npm test` for java script tests