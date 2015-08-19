## The Omlet API
#### The object model

 As introduced in the slides in class, the Omlet API for Web Apps is centered around the idea of a
RDLs, or rich deep link. <br>
 A rich deep link is a “deep link”, that is, a link that opens into an app instead of a web browser, with a set of associated metadata, such as a thumbnail, a title and a description. <br>
To create a RDLs, one would use the following API: <br>

```
var movie = { title: "Die Hard",
year: "1988",
rating: 10,
synopsis: "John McClane saves the day.",
thumbnail: "http://ia.media-imdb.com/images/M/
MV5BMTY4ODM0OTc2M15BMl5BanBnXkFtZTcwNzE0MTk3OA@@._V1_SX214_AL_.jpg" };
var rdl = Omlet.createRDL({
noun: "movie",
displayTitle: movie.title + " | Rotten Tomatoes",
displayThumbnailUrl: movie.thumbnail,
displayText: movie.synopsis,
json: movie,
webCallback: movie.links.alternate,
callback: window.location.href,
});
```

Here, we observe that the json argument is a free-form JSON object that represents all the state
and useful information of the web app. callback is the actual link location, and most probably will
always be window.location.href (that is, the current page). noun is a single word that generically
describes what is being shared. Here we choose movie, so that the app will show Joe shared a movie
in the notifications and chat list. The other fields should be self-explanatory. <br>

#### The app flow 
The interaction with a web app in Omlet follows two flows, which determine how the app receives
the data from the chat and how it shares back. <br>
In the first flow, the app is activated from the drawer, and it receives no data from the chat. In this case, the expectation is that the app will produce some data or state, that will be sent back to the chat. <br>
This happens through the call <br>
`Omlet.exit(rdl);` <br>
Where rdl is a rich deep link created as previously shown. <br>
As the name of the API implies, this call exits the app and returns to the chat. In other words,
apps in Omlet behave similarly to modal dialogs in desktop apps: they are summoned for a specific
purpose, they generate some interaction and some data, and they are closed after to let the user
go back to his main focus (in this case, the Omlet chat). <br>
A simpler form of sharing is also possible, where the app just generates some text, and shares it as

```
     var obj = {
          type: "text",
          data: {
               text: "First post!!"
          }
     }
     Omlet.exit(obj);
```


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