### Available Search Engines by Default 

You set a ```use``` parameter when creating a Search Index, which is the Search Engine you want to use.
Per default it is "minimongo", which allows you to stay reactive but you can easily change it:

```javascript
EasySearch.createSearchIndex('cars', {
    ...
    "use" : "elastic-search",
    ...
});
```

You can choose beetween following search engines:

__mongo-db (default)__
* Easy to set up
* no full text indexing

__elastic-search__
* Mature approach for bigger searches
* Also all documents are searchable

The search is always reactive, as long as you don't set ```reactive``` to be false (createSearchIndex).

### Adding your own search engine

It is possible to add your own integration for search engine, without losing any functionality of the Blaze Components and Javascript API.

```javascript
EasySearch.createSearcher(engineName, {
  'createSearchIndex' : function (name, options) {  },
  'search' : function (name, searchString, options[, callback]) { return Array; }
});
```

```createSearchIndex``` handles the synchronization of the collection, in the case of the "elastic-search" engine. Having a look at the [source code](https://github.com/matteodem/meteor-easy-search/blob/master/lib/searchers/elastic-search.js#L57) shows that observeChanges takes over a lot of troubling work when taking care of that problem.

```search``` is the main search method which is used every time a user searches with a Blaze Component or through the Javascript API.

It's **recommended** to have a look at the [already available search engines](https://github.com/matteodem/meteor-easy-search/tree/master/lib/searchers) before implementing your own. **Pull Requests** for additional search engines are welcome!