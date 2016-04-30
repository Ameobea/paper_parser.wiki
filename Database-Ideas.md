# Database Ideas
The purpose of the database is to hold information about networks that are pulled out of papers or submitted by users.  

To accomplish this task, I feel that a document-based noSQL solution would be the best way to go forward.  As opposed to a traditional relational database, document-based databases aren't restricuted to a table-based scheme with rows and columns.  Instead, data can be stored in *documents*, which can hold data that does not strongly conform to a tablular format.  

## Advantages of a document-based approach
The first and most immediate advantage of using a document-based database as opposed to a relational one is the ability to store data that doesn't strictly conform to a particalar set of columns.  

Due to the fact that information about networks that is stored in the database can consist of a wide variety of different types of information, a document-based database allows it to be stored and retrieved easily.  For example, one network may have a data point for centrality which another network does not have.  Due to the absense of a strict schema, this data can be stored in the database without having to create a column for every possible piece of data and insert NULL when it doesn't exist.  

## MongoDB
One database with which I have worked extensivley myself is MongoDB.  MongoDB is a popular open-source non-relational database that allows for information to be stored and retrieved in JSON format.  It also includes advanced capabilities that allow it to run javascript on the database to make advanced queries all within the confines of the database itself.  

### Performance and Usability
Drivers and APIs to interface with Mongo exist for almost all major languages, and I've worked with them extensively myself.  Integrating Mongo into applications, I've found, is a painless and natural process.  

As for the performance of the database, it is not as fast or efficient per-query as other relational databases due to the fact that the data is stored in a more complex structure.  However, this ineffiency can often be overcome through the reduction of queries made to the database or through using mongo's advanced capabilities to create more efficient queries.  

#### Indexes
In addition, schemas can be created to speed up queries that are known to come in a particular format.  For example, if a large part of the application's functionality relies on selecting all networks of a particular node count, an index can be built on the `node_count` field.  This will cause the database to order all data in a way that makes queries selecting based on the `node_count` field more efficient.  

More complex indexes can be built using more than one field to accomodate queries that rely on more than one index.  Mongo includes functionality for these and other queries natively and when applied correctly they can greatly improve the performance of the database.  

## Amazon Web Services DynamoDB
Another non-relational database with which I've worked is AWS's DynamoDB.  This database is entirely cloud-based and can be scaled dynamically to support varying levels of traffic.  It functions similarly to most other document-based databases in that data is stored in documents and can be queried based on any key individually.  

The main advantage of this database is the fact that we don't have to run and maintain a server (Amazon takes care of it all virtually) and that it can be scaled up and down to meet increasing or decreasing levels of demand dynamically and even automatically.  However, it is possible that if the database grows to a very large size, costs could become higher than they would be through managing a database locally or on a VPS.  

### Advanced Tools
DyanamoDB has some advanced monitoring and analytics tools that allow for high levels of percision and depth to be obtained for data flowing through the database.  Some of these tools, such as Streams, can be used to capture changes to the database as they happen and use those chanes to create events to do things such as build reports on activity, find areas of high activity/interest, or create interest profiles for users of the database without having to integrate that code into the frontend.  

## Alternatives
Of course, there are many alternatives to the ones that I have mentioned here.  If the rest of the development team feels a relational approach would be best suited or most easily used, it would absolutely be possible to make this happen using a traditional SQL-based storage method.  

There are also "graph databases" that exist which could be something we could check out.  I have little to no experience using them, but their name suggests that they may be useful for storing networks themselves or examining relationships between networks of different types.  