# Users
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|username   |string(150)|not null, unique|
|email      |string(50) |not null, unique|
|password   |           |not null        |
|createdAt  |date       |not null        |
|updatedAt  |date       |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Routes` association
* Sequelize `belongsToMany` `Parks` through `Visited` association
* Sequelize `belongsToMany` `Parks` through `Review` association

# Locations
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|name       |string(150)|not null, unique|
|createdAt  |date       |not null        |
|updatedAt  |date       |not null        |
* unique index on `name`
* Sequelize `hasMany` `Parks` association

# Parks
|column name|data type  |details               |
|-----------|-----------|----------------------|
|id         |integer    |not null, PK          |
|name       |string(150)|not null, unique      |
|locationId |integer    |not null,FK(Locations)|
|description|text       |not null              |
|createdAt  |date       |not null              |
|updatedAt  |date       |not null              |
* unique index on `name`
* Sequelize `belongsTo` `Locations` association
* Sequelize `belongsToMany` `Users` through `Visited` association
* Sequelize `belongsToMany` `Users` through `Review` association

# Routes
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |integer    |not null, PK      |
|name       |string(150)|not null          |
|userId     |integer    |not null,FK(Users)|
|createdAt  |date       |not null          |
|updatedAt  |date       |not null          |
* Sequelize `belongsTo` `Users` association
* Sequelize `hasMany` `Parks` association

# Visited
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |integer    |not null, PK      |
|userId     |integer    |not null,FK(Users)|
|parkId     |integer    |not null,FK(Parks)|
|rate       |integer    |                  |
|createdAt  |date       |not null          |
|updatedAt  |date       |not null          |

# Reviews
|column name|data type  |details           |
|-----------|-----------|------------------|
|id         |integer    |not null, PK      |
|userId     |integer    |not null,FK(Users)|
|parkId     |integer    |not null,FK(Parks)|
|text       |text       |not null          |
|createdAt  |date       |not null          |
|updatedAt  |date       |not null          |