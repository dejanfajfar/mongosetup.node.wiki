# connectTo

Opens a connection to the desired mongodb instance.

Used to start the promise chain used by __mongosetup.node__

    mongosetup.connectTo(connectionData);

 __connectionData:__

 An object containing all needed initialization data.

 * __connectionString__ (string, required): A standard mongodb connection string.
 * __logCallback__ (function, optional): Callback that intercepts all calls to the _console.log_ method. Used if the standard output is not to be used.

## Usage

    var mongosetup = require('mongosetup');

    var connectionData = {
      connectionString: "mongodb://localhost:27017/TestDB",
      logCallback: (message) => {...}
    };

    mongosetup.connectTo(connectionData).then(...);
