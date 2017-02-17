# List of supported Endpoints

## Authorization

### 1.0.2

| endpoint              | xAPI version  | PUT   | POST  | GET   | DELETE | Notes                                        | Links
| ---                   | ---           |:-----:|:-----:|:-----:|:------:| ---                                          |---
|  ~~/OAuth/initiate~~  | 1.0.2         | -     | x     | -     | -      | oAuth1 endpoint, not supported by lxHive     | [rfc5849 page 5](https://tools.ietf.org/html/rfc5849),<br>[xAPI, section 6.4](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#64-security)
|  /OAuth/login         | -             | -     | x     | x     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 6.4](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#64-security)
|  /OAuth/authorize     | 1.0.2         | -     | x     | x     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 6.4](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#64-security)
|  /OAuth/token         | 1.0.2         | -     | x     | -     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 6.4](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#64-security)
|  /auth/tokens         | -             |       | x     | x     | x      | create, get, delete temporary basic token    | [lxHive wiki](https://github.com/Brightcookie/lxHive/wiki/Issuing-temporary-access-tokens)
                                                                                                                        | [lxHive wiki](https://github.com/Brightcookie/lxHive/wiki/Issuing-temporary-access-tokens)
### 1.0.3

| endpoint              | xAPI version  | PUT   | POST  | GET   | DELETE | Notes                                        | Links
| ---                   | ---           |:-----:|:-----:|:-----:|:------:| ---                                          |---
|  ~~/OAuth/initiate~~  | 1.0.2         | -     | x     | -     | -      | oAuth1 endpoint, not supported by lxHive     | [rfc5849](https://tools.ietf.org/html/rfc5849),<br>[xAPI, section 4.1](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#41-oauth-10-authentication-scenarios-and-methods)
|  /OAuth/login         | -             | -     | x     | x     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 4.0](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#40-authentication)
|  /OAuth/authorize     | 1.0.2         | -     | x     | x     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 4.0](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#40-authentication)
|  /OAuth/token         | 1.0.2         | -     | x     | -     | -      |                                              | [rfc6749](https://tools.ietf.org/html/rfc6749#section-4.1),<br>[xAPI, section 4.0](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#40-authentication)
|  /auth/tokens         | -             |       | x     | x     | x      | create, get, delete temporary basic token    | [lxHive wiki](https://github.com/Brightcookie/lxHive/wiki/Issuing-temporary-access-tokens)

## xAPI Endpoints

### 1.0.2

| endpoint              | xAPI version  | PUT   | POST  | GET   | DELETE | Notes                                        | Links
| ---                   | ---           |:-----:|:-----:|:-----:|:------:| ---                                          |---
|  /about               | 1.0.2         | -     | -     | x     | -      | (JSON) info about LRS                        | [xAPI, section 7.7](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#77-about-resource)
|  /statements          | 1.0.2         | x     | x     | x     | -      | (JSON) create, retrieve xAPI statements      | [xAPI, section 7.2](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#72-statement-api)
|  /activities          | 1.0.2         | -     | -     | x     | -      | (JSON) retrieve s single activity            | [xAPI, section 7.5](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#75-activity-profile-api)
|  /activities/state    | 1.0.2         | x     | x     | x     | x      | (JSON) CRUD - state(s) of an activity        | [xAPI, section 7.4](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#74-state-api)
|  /activities/profile  | 1.0.2         | x     | x     | x     | x      | (JSON) CRUD - profile(s) of an activity      | [xAPI, section 7.5](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#75-activity-profile-api)
|  /agents              | 1.0.2         | -     | -     | x     | -      | (JSON) retrieve a single agent               | [xAPI, section 7.6](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#76-agent-profile-api)
|  /agents/profile      | 1.0.2         | x     | x     | x     | x      | (JSON) CRUD - profile(s) of an actor         | [xAPI, section 7.6](https://github.com/adlnet/xAPI-Spec/blob/1.0.2/xAPI.md#76-agent-profile-api)

### 1.0.3

| endpoint              | xAPI version  | PUT   | POST  | GET   | DELETE | Notes                                        | Links
| ---                   | ---           |:-----:|:-----:|:-----:|:------:| ---                                          |---
|  /about               | 1.0.3         | -     | -     | x     | -      | (JSON) info about LRS                        | [xAPI, section 2.8](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#28-about-resource)
|  /statements          | 1.0.3         | x     | x     | x     | -      | (JSON) create, retrieve xAPI statements      | [xAPI, section 2.1](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#21-statement-resource)
|  /activities          | 1.0.3         | -     | -     | x     | -      | (JSON) retrieve s single activity            | [xAPI, section 2.5](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#25-activities-resource)
|  /activities/state    | 1.0.3         | x     | x     | x     | x      | (JSON) CRUD - state(s) of an activity        | [xAPI, section 2.3](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#23-state-resource)
|  /activities/profile  | 1.0.3         | x     | x     | x     | x      | (JSON) CRUD - profile(s) of an activity      | [xAPI, section 2.7](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#27-activity-profile-resource)
|  /agents              | 1.0.3         | -     | -     | x     | -      | (JSON) retrieve a single agent               | [xAPI, section 2.4](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#24-agents-resource)
|  /agents/profile      | 1.0.3         | x     | x     | x     | x      | (JSON) CRUD - profile(s) of an actor         | [xAPI, section 2.6](https://github.com/adlnet/xAPI-Spec/blob/master/xAPI-Communication.md#26-agent-profile-resource)