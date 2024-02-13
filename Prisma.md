Prisma is a ORM, Object Relational Model. It is an API that handles SQL code and gives us a more eloquent interface to our database. 

## Creating a table

Tables are created in the prisma/schema.prisma file. Add a new model and its attributes and save the file.

Schema.prisma is just a blueprint, however. To actually generate the SQL code to run on our server, run ```npx prisma generate```. This makes a migration you can see in the migrations folder. To run the migration/SQL code on the server, run ```prisma migrate dev```.

To query the DB, see [Querying the Database](https://github.com/TypePerfection/Typerfection/wiki/Querying-the-Database)