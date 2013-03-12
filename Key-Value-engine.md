OrientDB can be used like a Key Value DBMS by using the unique MVRB-Tree index features.

# HTTP
OrientDB RESTful HTTP protocol allows to talk with a OrientDB Server instance using the [HTTP protocol](OrientDB-REST) and JSON. OrientDB supports also a highly optimized Binary protocol for superior performances.

## Operations
To interact against OrientDB indexes use the four methods of the HTTP protocol in REST fashion:

- **PUT**, to create or modify an entry in the database
- **GET**, to retrieve an entry from the database. It's idempotent that means no changes to the database happen. Remember that in IE6 the URL can be maximum of 2,083 characters. Other browsers supports major length, but if you want to stay compatible with all limit to 2,083 characters
- **DELETE**, to delete an entry from the database

## Create an entry ##
To create a new entry in the database use the [Index-PUT API](OrientDB-REST#link-Index).

Syntax: ```http://<server>:[<port>]/index/<index-name>/<key>```

Example:

HTTP PUT: http://localhost:2480/index/customers/jay
```json   
    {
      "name" : "Jay",
      "surname" : "Miner"
    }
```

HTTP Response 204 is returned.

## Retrieve an entry ##
To retrieve an entry from the database use the [Index-GET API](OrientDB-REST#link-Index).

Syntax: ```http://<server>:[<port>]/index/<index-name>/<key>```

Example:

HTTP GET: {{{http://localhost:2480/index/customers/jay}}}
HTTP Response 200 is returned with this JSON as payload:

```json   
    {
      "name" : "Jay",
      "surname" : "Miner"
    }
```
## Remove an entry ##
To remove an entry from the database use the [Index-DELETE API](OrientDB-REST#link-Index).

Syntax: ```http://<server>:[<port>]/index/<index-name>/<key>```

Example:

HTTP DELETE: ```http://localhost:2480/index/customers/jay```
HTTP Response 200 is returned

# Step-by-Step tutorial

Before to start assure you've a OrientDB server up and running. In this example we'll use curl considering the connection to localhost to the default HTTP post 2480. The default "admin" user is used.

## Create a new index
```
    > curl --basic -u admin:admin localhost:2480/command/demo/sql -d "create index mainbucket UNIQUE"
```
Response:
```json   
    { "result" : [ {"@type":"d","@version":0,"value":0,"@fieldTypes":"value=l"} ] }
```
