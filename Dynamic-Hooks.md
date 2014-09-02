# Dynamic Hooks
Dynamic [Hooks](Hooks.md) are more flexible than [Java Hooks](Java-Hooks.md), because can be changed at run-time and can run per document if needed, but are slower than [Java Hooks](Java-Hooks.md). Look at [Hooks](Hook.md) for more information.

To execute hooks against your documents, let your classes to extend `OTriggered` base class. Then define a custom property for the event you're interested on. The available events are:
- `onBeforeCreate`, called **before** creating a new document
- `onAfterCreate`, called **after** creating a new document
- `onBeforeRead`, called **before** reading a document
- `onAfterRead`, called **after** reading a document
- `onBeforeUpdate`, called **before** updating a document
- `onAfterUpdate`, called **after** updating a document
- `onBeforeDelete`, called **before** deleting a document
- `onAfterDelete`, called **after** deleting a document

Dynamic Hooks can call:
- [Functions](Functions.md), written in SQL, Javascript or any language supported by OrientDB and JVM
- Java static methods


## Example to setup a hook that acts at class level

```sql
CREATE CLASS Invoice EXTENDS OTriggered
ALTER CLASS Invoice CUSTOM onAfterCreate=invoiceCreated
```

Now let's create the function "invoiceCreated" in Javascript that print to console the invoice number created.

```sql
CREATE FUNCTION invoiceCreated "print('\\nInvoice created: ' + doc.field('number'));" LANGUAGE Javascript
```

Now try the hook by creating a new "Invoice" document.

```sql
INSERT INTO Invoice CONTENT { number: 100, notes: 'This is a test' }
```

And this will appear in the console:

```
Invoice created: 100
```