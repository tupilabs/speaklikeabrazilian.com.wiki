## Database

If you are using sqlite, you can use the following settings.

    DB_LOG=true
    DB_CONNECTION=sqlite

Then look at the config/database settings, for the sqlite connection and adjust as necessary.

It requires you to have a database/database.sqlite file to use as storage (you can just use touch to create an empty file).

Or if you are using MySQL, you can use the following in your .env file.

    DB_LOG=true
    DB_CONNECTION=mysql_docker
    DB_HOST=mysql
    DB_USERNAME=root
    DB_DATABASE=slbr
    DB_PASSWORD=passwordUsed

Or you can create a connection in the config/database.php file and reference it as DB_CONNECTION.

It can be convenient to install Aqua Datastudio or sqlite3, so that you can peek at the schema and
data if necessary. The DB_LOG option enables logging for every query. You probably don't want that
in production, so turn that on only during development.

## ElasticSearch

Speak Like A Brazilian uses ElasticSearch for search, and [shift31/laravel-elasticsearch](https://github.com/shift31/laravel-elasticsearch) to interface with the service
from Laravel. In your .env file, set the following entries:

* ES_SERVER=localhost:9200

Or if you are using the docker-compose set up

* ES_SERVER=elasticsearch:9200

The ElasticSearch default settings should enable you to use the search feature in Speak Like A Brazilian. Look at your .env dot file, and adjust any settings like hostname and port.

You can recreate the search index with an administrator user.