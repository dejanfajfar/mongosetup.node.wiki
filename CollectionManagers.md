# useCollection

    cp.useCollection(collectionName)

Selects the given collection and uses it for all subsequent actions.

> If the collection does not exist it is created

__collectionName__

The name of the collection to use or create

## Usage

    var mongosetup = require('mongosetup');
    var cp = mongoSetup.collectionPromises;

    var connectionData = {
      connectionString: "mongodb://localhost:27017/TestDB"
    };

    mongosetup
    .connectTo(connectionData)
    .then(cp.useCollection('MyCollection'))
    .catch(mongosetup.handleError());

# insertOne

    cp.insertOne(document)

Inserts the given document into the selected collection

__document__

Any object that should be inserted into the collection

## Usage

    var mongosetup = require('mongosetup');
    var cp = mongoSetup.collectionPromises;

    var connectionData = {
      connectionString: "mongodb://localhost:27017/TestDB"
    };

    mongosetup
    .connectTo(connectionData)
    .then(cp.useCollection('MyCollection'))
    .then(cp.insertOne({name: "Me"}))
    .catch(mongosetup.handleError());
