
* CMI interaction validation layer
* consolidate error output
* oAuth2: Resource Owner Password Credentials Grant (BB #47)

PLUS (reporting)

TODO: cleanup

* distinct GET bulk agents queries (Joerg) // for my APIkey
* activities search: `/plus/acitivties?where={"key":"value"}` // a mongo query
* statements search /plus/statements?mlimit=5&order=ASC // mlimit == Mongo limit (not xAPI limit), returns first 5 smt, plus pagination
* statements search /plus/statements?key=result&where={"key":"value"} // a mongo query
* statements search /plus/statements?key=authority&where={"key":"value"} // a mongo query
* statements search /plus/statements?key=context&where={"key":"value"} // a mongo query