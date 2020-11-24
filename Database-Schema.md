# Users
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|username   |string(150)|not null, unique|
|email      |string(50) |not null, unique|
|password   |           |not null        |
|createdAt  |dete       |not null        |
|updatedAt  |dete       |not null        |

# Location
|column name|data type  |details         |
|-----------|-----------|----------------|
|id         |integer    |not null, PK    |
|name       |string(150)|not null, unique|
|createdAt  |dete       |not null        |
|updatedAt  |dete       |not null        |

# Parks
|column name|data type  |details              |
|-----------|-----------|---------------------|
|id         |integer    |not null, PK         |
|name       |string(150)|not null, unique     |
|locationId |integer    |not null,FK(location)|
|description|text       |not null             |
|createdAt  |dete       |not null             |
|updatedAt  |dete       |not null             |

# Routes
