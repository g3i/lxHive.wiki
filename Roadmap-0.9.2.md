
* CMI interaction validation layer
* consolidate error output
* oAuth2: Resource Owner Password Credentials Grant (BB #47)

PLUS endpoint suggestions (reporting)

* distinct GET bulk agents queries
```
GET /plus/agents
//  all agents within within the scope of my APIkey
```
* activities search: 
```
GET /plus/acitivties?where={"key":"value"} 
// a mongo query,  within the scope of my APIkey
```

* statements search 
```
GET /plus/statements?mlimit=5&order=ASC 
// mlimit == Mongo limit (not xAPI limit), returns first 5 smt, plus pagination
```

* statements search 
```
/plus/statements?key=result&where={"key":"value"} // a mongo query
/plus/statements?key=authority&where={"key":"value"} // a mongo query
/plus/statements?key=context&where={"key":"value"} // a mongo query
```