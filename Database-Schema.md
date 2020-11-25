# Users
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|username   |string(50) |not null, unique|
|email      |string(255)|not null, unique|
|password   |           |not null        |
|createdAt  |date       |not null        |
|updatedAt  |date       |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Routes` association
* Sequelize `belongsToMany` `Parks` through `Visited` association

# States
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|name       |string(25) |not null, unique|
|createdAt  |date       |not null        |
|updatedAt  |date       |not null        |
* unique index on `name`
* Sequelize `belongsToMany` `Parks` through `Locations` association

# Parks
|column name|data type  |details               |
|-----------|-----------|----------------------|
|id         |integer    |not null, PK          |
|name       |string(150)|not null, unique      |
|description|text       |not null              |
|createdAt  |date       |not null              |
|updatedAt  |date       |not null              |
* unique index on `name`
* Sequelize `belongsToMany` `Users` through `Visited` association
* Sequelize `belongsToMany` `Routes` through `RoutesParks` association
* Sequelize `belongsToMany` `States` through `Locations` association

# Routes
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |integer    |not null, PK      |
|name       |string(150)|not null          |
|userId     |integer    |not null,FK(Users)|
|createdAt  |date       |not null          |
|updatedAt  |date       |not null          |
* Sequelize `belongsTo` `Users` association
* Sequelize `belongsToMany` `Parks` through `RoutesParks` association

# Visited
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |integer    |not null, PK      |
|userId     |integer    |not null,FK(Users)|
|parkId     |integer    |not null,FK(Parks)|
|rate       |integer    |                  |
|createdAt  |date       |not null          |
|updatedAt  |date       |not null          |
* Sequelize `hasMany` `Reviews` association

# Reviews
|column name|data type  |details             |
|-----------|-----------|--------------------|
|id         |integer    |not null, PK        |
|visitedId  |integer    |not null,FK(Visited)|
|text       |text       |not null            |
|createdAt  |date       |not null            |
|updatedAt  |date       |not null            |
* Sequelize `belongsTo` `Visited` association