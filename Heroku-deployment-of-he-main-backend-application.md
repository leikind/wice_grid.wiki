# Dynos of the main backend application

dyno                                     | $$$
-----------------------------------------| -------------
web                                      | 538.50
worker                                   | 36
worker_elasticsearch                     | 36
worker_ios_push_notifications            | 36
worker_mailer                            | 36
worker_notifications                     | 36
worker_notifications_next                | 36
worker_tasks                             | 0
worker_tracking                          | 36




# Add-ons for the main backend application

Paid add-ons:

add-on                                     | $$$
-----------------------------------------| -------------
Heroku Postgres :: Mauve                 | 200
Bonsai Elasticsearch                     | 150
Memcached Cloud                          |  66
Openredis                                |  52
Redis Cloud                              |  10
SSL Endpoint                             |  20


## Heroku Postgres :: Mauve

Main database.

### Configuration variables:

* DATABASE_URL - DB location
* DB_POOL  - size of the DB pool
* HEROKU_POSTGRESQL_MAUVE_URL do we need it?

####Plan

Standard 2  $200


## Bonsai Elasticsearch

Elasticsearch is a search server written in Java.
Frontback uses it for indexing and searching users.
See module [`IsSearchable`](https://github.com/Frntbac/frontback/blob/master/app/models/concerns/is_searchable.rb)  for more info.

In future we can use it for other search related functionalities.

#### Configuration variables:

* ELASTIC_SEARCH_URL - the main cluster URL

#### Docs

Heroku specific: https://devcenter.heroku.com/articles/bonsai

####Plan

Bonsai is an Elasticsearch provider independent from Heroku: https://bonsai.io.

Business  $150



## Memcached Cloud

Memcached is an in-memory cache and in Frontback it is used as a Rails cache store.

Rails cache is configured to use Memcached via the [dalli gem](https://github.com/mperham/dalli).

### Configuration variables:

* MEMCACHE_PROVIDER
* MEMCACHEDCLOUD_PASSWORD
* MEMCACHEDCLOUD_SERVERS
* MEMCACHEDCLOUD_USERNAME

See [`config/environments/production.rb`](https://github.com/Frntbac/frontback/blob/master/config/environments/production.rb#L17)


####Plan

Memcached Cloud is provided by [redislabs.com](https://app.redislabs.com).

1GB  $66



## Openredis

[Redis](http://redis.io/) is a super fast in-memory key-value store. It is currently only used for the communication
between the main webapp and background job workers, but in future it can serve as superfast
in-memory cache.

As of 15/10/2015 we use 4MB out of 500MB available.

The Heroku frontback application has two Redis addons configured: Openredis and Redis Cloud.
Redis Cloud comes from the same cloud provider  as Memcached Cloud: http://redislabs.com.

The application is configured to connect to Openredis.
RedisCloud is currently not used and costs money $10. The RedisCloud plan is also smaller: 100MB vs 500MB.
It possible that the previous team was  evaluating moving from Openredis to RedisCloud, either
to minimize the number of cloud providers (to have both Memcached and Redis from one could provider),
or for techical reasons.

We will have to benchmark both Redis providers to make a decision once we are in control.

#### Configuration variables:

* REDIS_URL - the URL to connect to the DB
* REDIS_POOL_SIZE

The following variables are not really used by they application and
they will/must be deleted when we are in complete control:

* OPENREDIS_URL
* REDIS_PROVIDER
* REDISCLOUD_URL

####Plan

Openredis is a Redis provider independent from Heroku: https://openredis.com.

Medium  $52


## Redis Cloud

[Redis](http://redis.io/) is a super fast in-memory key-value store. It is currently only used for the communication
between the main webapp and background job workers, but in future it can serve as superfast
in-memory cache.

The Redis database from Redis Cloud is not used by the application!

The Heroku frontback application has two Redis addons configured: Openredis and Redis Cloud.
Redis Cloud comes from the same cloud provider  as Memcached Cloud: http://redislabs.com.

#### Configuration variables:

* REDIS_URL - the URL to connect to the DB
* REDIS_POOL_SIZE

The following variables are not really used by they application and
they will/must be deleted when we are in complete control:

* REDISCLOUD_URL

####Plan

Redis Cloud comes from the same cloud provider  as Memcached Cloud: http://redislabs.com.

100MB  $10

## SSL Endpoint

Adds SSL.

###Plan

$20

## Deploy Hooks

Used to integrate with our Slack team.

###Plan

Test, free

##  Hipchat

To be deleted as soon as we are in control

###Plan

Test, free


## PostgreSQL Studio

PostgreSQL Studio is a Heroku add-on for providing a web-based user interface
for Postgres.

### Configuration variables:
* PGSTUDIO_URL


###Plan

Test, free


## Newrelic

Powerful Application Performance Management (http://newrelic.com)

### Configuration variables:
* NEW_RELIC_LICENSE_KEY
* NEW_RELIC_LOG

###Plan

Test, free

## Librato

Application metrics: https://www.librato.com

Custom metrics are currently disabled in the code. TO DO: find out why.

### Configuration variables:
* LIBRATO_PASSWORD
* LIBRATO_TOKEN
* LIBRATO_USER


## HostedGraphite

One more application metrics: https://www.hostedgraphite.com

Not really used. TO DO: why are there two application metrics tools?

### Configuration variables:
* HOSTEDGRAPHITE_APIKEY

###Plan

Test, free

