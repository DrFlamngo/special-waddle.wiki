## The Stack
Instead of MySQL in the xampp stack we used Mongodb.

* X Cross-platform
* A Apache
* M _MySQL_ MongoDB
* P PHP
* P Perl


***

To do this we used a dependency manager called Composer to create files necessary for apache to understand Mongo Shell Syntax.




***

We can now perform CRUD operations using PHP with Mongo operators.

### GET
https://github.com/DrFlamngo/special-waddle/blob/2745d7b0df26838bdac89c7c222e23e0a88dc885/compare.php#L41


### PUT
https://github.com/DrFlamngo/special-waddle/blob/2745d7b0df26838bdac89c7c222e23e0a88dc885/add.php#L30


***

### Output

We use a PHP function to display the names of those who match you search query.

https://github.com/DrFlamngo/special-waddle/blob/2745d7b0df26838bdac89c7c222e23e0a88dc885/matches.php#L17

## How Did We Display The Info?

We need to look at how documents are modeled in mongodb.

https://www.mongodb.com/docs/manual/core/data-modeling-introduction/

Note that movies are a embedded sub-document in each object.

## How does our data make a round trip?

To show you, we will do a live demo. 

Name: Logan <br>
Movies:<br>
Avengers <br>
Looper <br>
The Batman <br>
Parasite <br>
John Wick <br>

We will check Atlas to see the object added.

https://cloud.mongodb.com/v2/622a7c06ff5e5744920ec247#metrics/replicaSet/624caccf691be0189e843ef2/explorer/movieuser/user/find

To make sure it makes a full trip we will search for matches using the movies above. Meaning Logan should be one of our matches.