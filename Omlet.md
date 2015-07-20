### The document API
 In addition to preserving state through a rich deep link, in Omlet it is possible to store state in
documents, which are just named JSON blobs associated with an identity.

```
Omlet.document = {
 create: function(success, error),
 get: function(reference, success, error),
 update: function(reference, func, parameters, success, error),
 watch: function(reference, onUpdate, success, error),
 unwatch: function(reference, success, error)
}
```


 Each function is asynchronous and accepts optionally a success callback, which is called with
the result of the call in case of success (as a JSON object), and an error callback which is invoked
if errors occur.
 The successful result of a create call is an object whose Document property is a document
reference that can be serialized and can be passed to the other calls. The successful result of get
is the document itself. Other calls don’t have a meaningful successful result and for them the
argument to success should be ignored.
 The func argument to update is called to generate the document or to update it with the new
parameters. It is passed the old document as the first argument, and the app specified parameters
as the second.