You can set a ```use``` parameter when creating a Search Index, which is the Search Engine you want to use.
Per default it is "minimongo", which allows you to stay reactive but you can easily change it:

```javascript
EasySearch.createSearchIndex('cars', {
    ...
    "use" : "elastic-search",
    ...
});
```

You can choose beetween following search engines:

__minimongo (default)__
* reactive
* only docs that the client has available are searchable (permissions)
* good for searches with a small amount of documents

__mongo-db__
* Same as minimongo but on the server
* All documents in the DB are searchable!
* not reactive

__elastic-search__
* Mature approach for bigger searches
* Also all documents are searchable
* not reactvive

The ```search``` method is reactive when using "minimongo", otherwise it just returns the data set found on the server.