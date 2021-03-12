
Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `belongsToMany` `Squads` association through `SquadUsers`
- Sequelize `hasMany` `Events` association
- Sequelize `hasMany` `Squads` association


## `Games`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`           | string    | not null, unique          |
| `image` | string | |
| `genres`       | array    | not null, unique          |
| `rating`       | float    | not null, unique          |
| `metacritic`       | integer    | not null, unique          |
| `platforms`       | array    | not null, unique          |
| `released`       | string    | not null, unique          |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsToMany` `Squads` association through `SquadGames`
- Sequelize `hasMany` `Events` association

## `Squads`

| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `squadName`          | string    | not null, unique                       |
| `description`              | string    | not null                       |
| `captainId`              | integer    | not null, foreign key                       |
| `primaryType`              | string    | not null                       |
| `secondaryType`              | string    |                        |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- unique index on `squadName`
- Sequelize `belongsToMany` `Users` association through `Squadmates`
- Sequelize `belongsToMany` `Games` association through `SquadGames`
- Sequelize `hasMany` `Events` association
- Sequelize `belongsTo` `Users` association

## `Events`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null          |
| `date`            | date  | not null                  |
| `details`         | text  |                           |
| `userId`          | integer   | not null, foreign key     |
| `squadId`         | integer   | not null, foreign key     |
| `gameId`          | integer   | foreign key               |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Squads` association
- Sequelize `belongsTo` `Games` association

## `SquadGames`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `gameId`          | string    | not null, foreign key     |
| `squadId`         | string    | not null, foreign key     |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- gameId references `Games`
- squadId references `Squads`

## `UserGames`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `gameId`          | string    | not null, foreign key     |
| `userId`         | string    | not null, foreign key     |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- gameId references `Games`
- userId references `Users`

## `Squadmates`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `userId`          | string    | not null, foreign key     |
| `squadId`         | string    | not null, foreign key     |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- userId references `Users`
- squadId references `Squads`