Previous : [[Tutorial: Run the server]] - Next: [[Tutorial: Basic Concepts]]

To use the database let's start from the command line console by executing **console.sh** (or **console.bat** on Windows) in bin directory:

    > cd bin
    > ./console.sh

This is the welcome message:

    OrientDB console v.1.4.0-SNAPSHOT (build 43) www.orientechnologies.com
    Type 'help' to display all the commands supported.
    
    orientdb>

## Connect to a database ##
To connect to the server was launched before, you must run the *connect* command from the console by specifying the coordinates of the server, username and password. By default each database has the "admin" user with password "admin". To connect to the *demo* database of the local server use:

    > connect remote:localhost/demo admin admin
    Connecting to database [remote:localhost/demo] with user 'admin'...OK

Let's analyze the URL used: remote:localhost/demo. The first part is the protocol, *remote* in this case, and means to contact the server using the TCP/IP protocol. *localhost* is the host name or the IP address where the server resides, in this case is on the same machine of the console (client). *demo* is the name of the database that we want to connect. 

Both the distributions come with a database:
- Classic Edition has the **demo** database as the result of all the test cases
- Graph Edition has the **tinkerpop** database as the Graph of the Grateful Dead's concerts.

If you've downloaded the Graph Edition replace "demo" with "tinkerpop". These two databases will be just fine as beginning to explore the characteristics of OrientDB till we will create a new one.

Previous : [[Tutorial: Run the server]] - Next: [[Tutorial: Basic Concepts]]