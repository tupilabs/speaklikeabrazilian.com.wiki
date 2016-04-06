SLBR uses ElasticSearch for search, and shift31/laravel-elasticsearch to interface with the service
from Laravel. In your .env file, set the following entries:

* ES_SERVER=localhost:9200

Or if you are using the docker-compose set up

* ES_SERVER=elasticsearch:9200
