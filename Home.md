# ![lxHive](https://github.com/Brightcookie/lxHive/raw/master/public/assets/images/lxHive.logo.png)

##Introduction

lxHive is a new LRS (Learning Record Store), actively developed by [Brightcookie](http://www.brightcookie.com/). It's main intent is to be an intersection between flexibility, readability and speed.
    
#### Features

* Aims to implement the [xAPI](https://github.com/adlnet/xAPI-Spec) spec in its entirety
* Follows PSR-0 conventions and coding standard: autoload friendly
* Built on top of a solid and extensively tested framework - Slim
* Tested and well-documented

#### Supported xAPI versions

* 1.0.3

##Installation

#### Requirements

  * MongoDB
  * PHP >= 5.4, with [mongo extension](http://php.net/manual/en/mongo.installation.php)
  * [Composer](https://getcomposer.org/)
  * OpenSSL
  * (optional) PHPUnit to run unit tests.

You should use `composer` to install lxHive. It will automatically install any dependencies you might need and want.

### API

#### xAPI introduction
    
[xAPI](https://github.com/adlnet/xAPI-Spec) is a service that allows for statements of experience to be delivered to and stored securely in a Learning Record Store (LRS). The xAPI specification is maintainted by the Advanced Distributed Learning (ADL) Initiative, sponsored by the Office of the United States Under Secretary of Defense for Personnel and Readiness.

#### Supported xAPI endpoints

All [xAPI endpoints](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI.md#AppendixF), as specified by the xAPI spec, are supported. 

#### Additional endpoints and parameters

In addition, lxHive supports several additional, non-spec endpoints and parameters by default.
    
These include:

* ##### [[Temporary authentication token generation [POST /auth/tokens]|Issuing temporary access tokens]]

* ##### Count property in Statements GET
An additional `count` parameter is provided in the root of the returned document to help developers iterate through all of the Statements.

Stored statements with file attachments are always served as type `application/json` with a `fileUrl` (GET).
    
## Extending lxHive

Extending lxHive is easy. It's as simple as creating a couple new classes and adding them to your project. We are working towards adding an even simpler integration model, where you'd only need to include a composer package to add a new feature.

#### Plus endpoints
    
lxHive was written ground up with the goal of being easily extensible. As such, it is simple to add your own endpoints in the Plus namespace. To add a new basic endpoint you will most likely create 3 files - a controller, residing in the "Resource/{version}" folder, a "Service" where you manipulate/parse any data that needs to be presented and a "View" which is then presented to the user. More advanced use cases may require adding a new MongoDB collection and documents. 

A complete tutorial to creating a new Plus endpoint can be found in [[Creating a new plus endpoint|Creating a new plus endpoint]].

## xAPI Versioning

When issuing all requests, except to /about and /oauth endpoints, you must include the `X-API-Version` header, so that lxHive knows by which version of the xAPI spec it should treat your request. As a result of careful planning, lxHive is inherently backwards and forwards compatible, meaning your xAPI-reliant apps will never stop working.

## Server modes

lxHive can run either in development or production mode. When in development mode, stack traces are printed when errors and exceptions are raised instead of their xAPI spec counterparts. **This is important when testing xAPI spec compliance, as you will get several failures if you do not switch to production mode.**
The server mode can be specified during setup, written directly in your Config.yml file or overridden using the SLIM_MODE environment variable. The names of the modes for production and development are "production" and "development", respectively.

## Authorisation model

#### Clients

A client is the application that is requesting the permissions in the users' name. This is usually an LMS or a standalone activity.

#### Agents

An agent is classified as a Person, which is the actual end-user performing all the actions that need to be tracked via xAPI.
    
#### Basic authentication

lxHive supports basic authentication as a method to authenticate. At the moment, setting up a basic token is recommended for machine-to-machine communication and for creation of administrative *supertokens*. 
    
#### OAuth

lxHive supports OAuth 2.0 out of the box. Currently, we support the "Auth Code" flow. It is the preferred method of authentication when dealing with end users (real humans).
    
## Administration

#### Using the console

The **X** tool is the lxHive administrators' best friend. It enables you to administrate all parts of the LRS, ranging from setting up MongoDB indexes, adding OAuth clients, Basic auth tokens, new users, etc. This goes without saying, but you should restrict access to this tool only to administrators, as it provides full access to all LRS data.

** This is the current command set available via X: **

```
Available commands:
 help                  Displays help for a command
 list                  Lists commands
auth
 auth:basic:create     Creates a new basic auth token
 auth:basic:delete     Deletes a token
 auth:basic:expire     Expires a token
 auth:basic:list       List tokens
 auth:scope:create     Creates a new authentication scope!
oauth
 oauth:client:create   Creates a new OAuth client
 oauth:client:list     Lists OAuth clients
setup
 setup:db              Sets up the MongoDB database
 setup:oauth           Sets up default OAuth scopes
user
 user:create           Creates a new user
```

**Tip:** Multi-select commands accept comma-separated values

```
Please select which permissions you would like to enable (defaults to super). If you select super, all other permissions are also inherited: 
  [0] super
  [1] statements/read
  [2] statements/read/mine
  [3] attachments
  [4] state
  [5] profile
  [6] define
  [7] all/read
  [8] all
 > 1,3,4
```

#### Using the configuration files

Several aspects of lxHive are controlled via YAML configuration files. These are located in the src/xAPI/Config directory. The defaults are in `Config.yml`, however you can override them in `Config.production.yml` or `Config.development.yml` files. The default mode is `production` (subsequently `Config.production.yml` is loaded), however, when developing, you can change it [by setting the `SLIM_MODE` variable](#server-modes) to `development`.

## Functional tests

The aim of the lxHive is to eventually achieve full (100%) compatibility with ADL's official test suite. We also regularly perform tests using other tools such as our own proprietary test suites, one of which is publicly available [here](https://github.com/sraka1/xAPITests).

##### Current test status
| Name | Result |
|---|---|
| ADL test suite | NaN% passing |
| Jasmine (private) test suite | 100% passing |
| Postman test suite | 100% passing |

## Semantic versioning

lxHive follows the guidelines of semantic versioning, as described [here](http://semver.org/).

## Development guidelines

If you're a developer, we greatly encourage you to open issues, make enhancements and fix any bugs you might find. When doing so, you should follow our [[development guidelines|Development guidelines]].