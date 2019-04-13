Welcome to the wavecloud wiki!


## Users Schema

Find the Users schema for wavecloud below.

|column name                    |data type                    |details       |
|-------------------------------|-----------------------------|---------------
|id                             |integer                      |not null, primary key
|username                       |string                       |not null, indexed
|email                          |string                       |not null, indexed, unique
|password digest                |string                       |not null
|session token                  |string                       |not null, indexed
|update at                      |datetime                     |not null
|created at                     |datetime                     |not null
