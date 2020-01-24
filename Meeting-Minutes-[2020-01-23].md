**Date**: January 23rd, 2020  
**Duration**: 1h30  
**Present**: Simon, Minh-Tam, Luc, Émilie, Karin, Daniela  
**Chair**: Simon (team lead)  
**Minutes**: Daniela

***

* Discussed the [program breakdown](https://github.com/emilie-martin/SOEN341-InsertName/wiki/Program-Breakdown).
* Recap on the Model-View-Controller (MVC) pattern and General Project pattern
  * Controller → each controller handles one specific action, contains all needed functions for that action, and processes the request (PUT, POST, DELETE, GET).
  * Everything must go through the controller first
    * Ex: Spring Boot: use @controller notation to have it start listening for HTTP requests
  * Model → Get and manipulate data and interaction with database
  * View →  UI, we will be return a set of data (JSON)
* Discussed division of labour for services
  * Buddy system: two people will be designated to a feature to handle and master
* Discussed testing:
  * Focus unit tests on basic components only for front-end
  * Unit tests for service classes for back-end
* Discussed organization of main models related to the user

* Discussed databases:
  * Query data from db
    * Hibernate: tool to create tables in databases automatically
      * Data can’t be stored as arrays: each table data is a single entity; Hibernate can simplify this for us
* MySQL
* Discussed creation of tickets

End of each sprint will result in brief documentation of work done  
Foreign key > primary key of another post to associate comment to post
