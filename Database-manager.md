# connectTo

Opens a connection to the desired mongodb instance.

Used to start the promise chain used by __mongosetup.node__

## Usage

    var mongosetup = require('mongosetup');

    var connectionData = {
      connectionString: "mongodb://localhost:27017/TestDB",
      logCallback: (message) => {...}
    };

    mongosetup.connectTo(connectionData).then(...);