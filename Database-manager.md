# connectTo

    mongosetup.connectTo(connectionData);

Opens a connection to the desired mongodb instance.

Used to start the promise chain used by __mongosetup.node__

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

# handleError

    promise.reject({context, error}).catch(mongosetup.handleError());

Used at the end of the promise chain as the __catch__ handler.

Return a function that handles promise chain errors and tries to perform a clean up.

If the _Promise.reject_ function has been called with only an __Error__ then the error stacktrace will be printed to the standard error output using _console.error_.

If the _Promise.reject_ function has been called with a object containing both the __context__ and the __error__ then the used DB connection is closed before exiting.

## Usage

    var mongosetup = require('mongosetup');

    var connectionData = {
      connectionString: "mongodb://localhost:27017/TestDB"
    };

    mongosetup.connectTo(connectionData).then(...).catch(mongosetup.handleError());
