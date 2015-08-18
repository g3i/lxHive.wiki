
* CMI interaction validation layer
* consolidate error output
* oAuth2: Resource Owner Password Credentials Grant (BB #47)

PLUS endpoint suggestions (reporting)

* distinct GET bulk agents queries within the scope of my APIkey
* activities search: 

`/plus/acitivties?where={"key":"value"} // a mongo query,  within the scope of my APIkey`

* statements search 

`/plus/statements?mlimit=5&order=ASC // mlimit == Mongo limit (not xAPI limit), returns first 5 smt, plus 
pagination`

* statements search 
`/plus/statements?key=result&where={"key":"value"} // a mongo query`

`/plus/statements?key=authority&where={"key":"value"} // a mongo query`

`/plus/statements?key=context&where={"key":"value"} // a mongo query`