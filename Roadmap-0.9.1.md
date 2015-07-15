0.9.1
* Meta collection, Spam - log auth/apikey on all POST/PUT/DELETE requests (RM#3047)
* Include StatementRefs in StatementResults (#1)
* custom theme for Oauth login (see also #8 and RM#1596)
* ADL tests: 100% conformance tor statements api (various RM issues, re-test)

0.9.0 issues
* reject Content-Type text/plain; charset=UTF-8 requests (RM#1628)
* /oauth/login - remember me tickbox
* fix: Routing(RM#1624)
* CLI: same error handler as core app (RM#1705)
* mongo errors to xAPI conform errors (RM#1556)
* fix activity validation for activity profiles (#9)