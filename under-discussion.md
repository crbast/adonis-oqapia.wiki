Config : 
- default language
- use Session
- language not found action 
   - (in config file) -> action example : `notFound: () => { ... }`
   - new Exception

New route : 
```js
Route.any('lang:?').middleware('oqapia')
```

ToDo : 
- All in one controller