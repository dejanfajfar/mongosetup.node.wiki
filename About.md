# What is mongosetup.node

__mongosetup.node__ is a node.js package with minimal dependencies that enables you to setup your mongodb database before you actually save data in it.

# What do we gain with mongosetup.node

Setting up the mongodb database using __mongosetup.node__ is somewhat equal to using a setup script but you can run it without having the mongodb runtime installed on your environment. 

All you need is a running node.js installation and the setup "script" and you are ready to run. A short description of how to do this can be found in our [quick start guide](https://github.com/dejanfajfar/mongosetup.node/wiki/Quick-Start).

# Disadvantages of using mongosetup.node

Me being the creator of this little package the disadvantages could be a little bias. 

Trying to be objective here I can see two big disadvantages of using mongosetup.node:

1. You add another dependency to your code
1. You write your database initialization and upgrade scripts in a predefined format that is not really supported by anything else on the internet.

# Who is behind this

Currently I am the only one actively working on the codebase. The functional scope of the package is at a state where I am more concentrated with code quality and test coverage, so for now I can handle it without releasing a new version every day.

This does not mean that I would not appreciate a little help with coding. If interested just contact me. 

My [contact details are here](https://github.com/dejanfajfar)