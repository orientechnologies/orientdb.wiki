# Dynamic Hooks
Dynamic [Hooks](Hooks.md) are more flexible than [Java Hooks](Java-Hooks.md), because can be changed at run-time and can run per document if needed, but are slower than [Java Hooks](Java-Hooks.md).

To execute hooks against your documents, let your classes to extend `OTriggered` base class. Then define a custom property for the event you're interested on. The available events are:
- `onBeforeCreate`, called **before** creating a new document
- `onAfterCreate`, called **after** creating a new document
- `onBeforeRead`, called **before** reading a document
- `onAfterRead`, called **after** reading a document
- `onBeforeUpdate`, called **before** updating a document
- `onAfterUpdate`, called **after** updating a document
- `onBeforeDelete`, called **before** deleting a document
- `onAfterDelete`, called **after** deleting a document
