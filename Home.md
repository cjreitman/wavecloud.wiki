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

## Songs

Find the Songs schema for wavecloud below.

|column name                    |data type                    |details       |
|-------------------------------|-----------------------------|---------------
|id                             |integer                      |not null, primary key
|artist_id                      |integer                      |not null, indexed
|song_name                      |string                       |not null, indexed, unique
|update at                      |datetime                     |not null
|created at                     |datetime                     |not null

## Artists

Find the Artists schema for wavecloud below.

|column name                    |data type                    |details       |
|-------------------------------|-----------------------------|---------------
|id                             |integer                      |not null, primary key
|artist_name                    |string                       |not null, indexed
|update at                      |datetime                     |not null
|created at                     |datetime                     |not null

## Likes

Find the Likes schema for wavecloud below.

|column name                    |data type                    |details       |
|-------------------------------|-----------------------------|---------------
|id                             |integer                      |not null, primary key
|song_id                        |integer                      |not null, indexed
|user_id                        |integer                      |not null, indexed
|update at                      |datetime                     |not null
|created at                     |datetime                     |not null