# MongoDB

## Setup

First, we initialize a Mongo cluster by selecting a local path (in which the data will be stored) `<local-path>` and running:

```
docker run -p 27017:27017 -v <local-path>:/data/db mongo
```

Now the database is running locally (IP address of the `localhost` is `0.0.0.0`) at port 27017. **MongoDB Compass** can be leveraged both to create and organize the databases and collections of the cluster; as well as the *mongo shell* (no IDE, just CLI).

Actually, using the *mongo shell* one could access and connect to a remote Mongo database with the syntaxis:

```
mongo --username alice --password --authenticationDatabase admin --host mongodb0.examples.com --port 2801
```

Once the database & collection has been created, we can start querying both using the *mongo shell*, the **MongoDB Compass** or the **Python API**: `pymongo`:

```jsx
import pymongo  # conda install -c anaconda pymongo
myclient = pymongo.MongoClient("mongodb://localhost:27017/")
```

Assuming we have a database called `ub` with a collection name `restaurants`...

```jsx
db = myclient.get_database('ub')
_collection = db.restaurants
```

## Some queries

```jsx
cursor = db.restaurants.find(
    {
        "cuisine" : {'$ne': "American "},
        "grades.score" :{'$gt': 70},
        "address.coord" : {'$lt': -65.754168}
    })
```