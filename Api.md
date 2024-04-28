# API Documentation

## API Endpoints

### Game Endpoints

#### Upload game

<details>
 <summary><code>POST</code> <code><b>/games/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> |           |           |                         |                                                                       |

##### Request Body
Request body is a file

##### Responses

> | http code | content-type              | response header                   | response body                                                       |
> |-----------|---------------------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`     | `text/plain;charset=UTF-8`| `content-location: /games/{uuid}` |                                                                 |
> | `400`     | `application/json`        |                                   | `{"message":"{reason}"}`                            |
> | `405`     | `application/json` |                                   | `{"message":"Method not allowed"}`                     |
> | `409`     | `application/json`        |                                   | `{"message":"Game is already existing"}`               |
> | `500`     | `application/json`        |                                   | `{"message":"{reason}"}`                  |
> | `504`     | `application/json`        |                                   | `{,"message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
tbd

</details>

------------------------------------------------------------------------------------------

#### Get all uploaded games

<details>
 <summary><code>GET</code> <code><b>/games/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|


##### Responses

> | http code | content-type             | response header | response body                                                       |
> |-----------|--------------------------|-----------------|---------------------------------------------------------------------|
> | `200`     | `application/json`       |                 | `"games:"[{"uuid":"16ae9a94-bbdc-4310-bf9c-36ea98c11fc9","name":"example"}]`                                  |
> | `405`     | `text/html;charset=utf-8`|                 | `{"message":"Method not allowed"}`                     |
> | `500`     | `application/json`       |                 | `{"message":"Internal Server Error"}`                  |
> | `504`     | `application/json`       |                 | `{"message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
tbd

</details>

------------------------------------------------------------------------------------------

#### Get the status of a game

<details>
 <summary><code>GET</code> <code><b>/games/{id}/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id        |  required | string                  | uuid of the game                                                      |

##### Responses

> | http code | content-type              | response header | response body                                                        |
> |-----------|---------------------------|-----------------|----------------------------------------------------------------------|
> | `200`     | `application/json`        |                 | `{"uuid":"16ae9a94-bbdc-4310-bf9c-36ea98c11fc9","name":"example","status":"installing","url":"https://example.com"}`|
> | `405`     | `application/json` |                 | `{"message":"Method not allowed"}`                      |
> | `404`     | `application/json`        |                 | `{"message":"Game not found"}`                          |
> | `500`     | `application/json`        |                 | `{"message":"{reason}"}`                   |
> | `504`     | `application/json`        |                 | `{"message":"Kubernetes Control Server not reachable"}` |

##### Example cURL
tbd

</details>

------------------------------------------------------------------------------------------

#### Delete a game

<details>
 <summary><code>DELETE</code> <code><b>/games/{id}/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id        |  required | string                  | uuid of the game                                                      |

##### Responses

> | http code | content-type              | response header | response body                                                       |
> |-----------|---------------------------|-----------------|---------------------------------------------------------------------|
> | `204`     | `text/html;charset=utf-8` |                 |                                                                     |
> | `405`     | `application/json` |                 | `{"code":"405","message":"Method not allowed"}`                     |
> | `404`     | `application/json`        |                 | `{"code":"404","message":"Game not found"}`                         |
> | `500`     | `application/json`        |                 | `{"code":"500","message":"{reason}"}`                  |
> | `504`     | `application/json`        |                 | `{"code":"504","message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
tbd

</details>

------------------------------------------------------------------------------------------