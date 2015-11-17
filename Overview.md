In this page will explain how the code is structured and which techs we're using.

## Overall

The project structure was made to be as flat and intuitive as possible, so the folders organization goes like this:

* **assets** - contains all the fonts, images and less files used by the admin area, which is compiled and sent to the public folder on build
* **lib** - where all the code goes
* **migrations** - will contain all the migration files

Beyond these, there is of course the configuration, build and index files of the app in the root folder. 

### Lib folder

So this is obviously the most important folder of the app, since it's where pretty much all the code goes into. So the most important organization aspect of this folder is separating:

* **client code** - code specific for the client side
* **server code** - code specific for the server side
* **common** - code which is run both client and server side

This is quite important to keep things organized. The client code goes into the client folder, the server's to the server folder and the common code simply goes into the lib/ organized of course by concern, such as components, containers, reducers, etc.

#### Server

So as said above in this folder goes the code respective for the server side only. Here we use:

* **GraphQL** - to respond to queries and mutations from the client side
* **Mongo** - for the database
* **Mongoose** - to make mongo operations easier and to be able to define strict schemas to each collection, for validation and security purposes


(IN PROGRESS)