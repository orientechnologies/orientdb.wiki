# Guide to improve performance of Graph Database

This guide is specific for the Graph Database. Please be sure to read the generic guide to the [[Performance-Tuning|Performance-Tuning]].

# Massive Insertion

See [[Generic improvement on massive insertion|Performance-Tuning#massive_insertion]].

## Disable validation

Every time a graph element is modified, OrientDB executes a validation to assure the graph rules are all respected, that means:
- put edge in out/in collections
- put vertex in edges in/out

Now if you use the Graph API without bypassing graph element manipulation this could be turned off with a huge gain in performance:

    graph.setValidationEnabled(false);

## Reduce vertex objects

You can avoid the creation of a new ODocument for each new vertex by reusing it with ODocument.reset() method that clears the instance making it ready for a new insert operation. Bear in mind that you will need to assign the document with the proper class after resetting as it is done in the code below.

*NOTE: This trick works ONLY IN NON-TRANSACTIONAL contexts, because during transactions the documents could be kept in memory until commit.*

Example:
```java
    db.declareIntent( new OIntentMassiveInsert() );
    
    ODocument doc = db.createVertex("myVertex");
    for( int i = 0; i < 1000000; ++i ){
      doc.reset();
      doc.setClassName("myVertex");
      doc.field("id", i);
      doc.field("name", "Jason");
      doc.save();
    }
    
    db.declareIntent( null );
```

## Cache management

Graph Database, by default, caches the most used elements. For massive insertion is strongly suggested to disable cache to avoid to keep all the element in memory. [[Massive Insert Intent|Performance-Tuning#use_the_massive_insert_intent]] automatically sets it to false.
```java
    graph.setRetainObjects(false);
```