# API Documentation

## API Endpoints

### Game Endpoints

#### Upload game

<details>
 <summary><code>POST</code> <code><b>/games/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | title     | required  | string                  |   Title of the uploaded game                                          |

##### Request Body
Request body is a file

##### Responses

> | http code | content-type              | response header                   | response body                                                       |
> |-----------|---------------------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`     | `text/plain;charset=UTF-8`| `content-location: /games/{uuid}` |                                                                 |
> | `400`     | `application/json`        |                                   | `{"message":"{reason}"}`                            |
> | `401`     | `application/json`        |                                   | `{"message":"invalid token"}`                            |
> | `405`     | `application/json` |                                   | `{"message":"Method not allowed"}`                     |
> | `409`     | `application/json`        |                                   | `{"message":"Game is already existing"}`               |
> | `500`     | `application/json`        |                                   | `{"message":"{reason}"}`                  |
> | `504`     | `application/json`        |                                   | `{"message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
`curl --location 'http://localhost:8080/games/?title=FirstUpload' \
--form 'file=@"/C:/Users/Kai/Downloads/Alwa'\''s Awakening (Demo).nes"''`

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
> | `200`     | `application/json`       |                 | `"games:"[{"id": "5f31ba81-d41c-4b9c-ab1c-c90ceb07e5a3","title": "Mock1","status": "installed","url": "https://localhost:4200"},{"id": "92db29ed-54bb-4f40-aa03-2edca26974c6","title": "Mock2","status": "installed","url": "https://localhost:4200"}]`                                  |
> | `401`     | `application/json`        |                                   | `{"message":"invalid token"}`                            |
> | `405`     | `text/html;charset=utf-8`|                 | `{"message":"Method not allowed"}`                     |
> | `500`     | `application/json`       |                 | `{"message":"Internal Server Error"}`                  |
> | `504`     | `application/json`       |                 | `{"message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
`curl --location 'http://localhost:8080/games/'`

</details>

------------------------------------------------------------------------------------------

#### Get a specific game

<details>
 <summary><code>GET</code> <code><b>/games/{id}/</b></code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id        |  required | string                  | uuid of the game                                                      |

##### Responses

> | http code | content-type              | response header | response body                                                        |
> |-----------|---------------------------|-----------------|----------------------------------------------------------------------|
> | `200`     | `application/json`        |                 | `{"id": "5abbf73d-f1bd-4fa5-8c38-5348a23ed465","title": "Mock","status": "installed","url": "https://localhost:4200"}`|
> | `401`     | `application/json`        |                                   | `{"message":"invalid token"}`                            |
> | `403`     | `application/json`        |                                   | `{"message":"You don't have permission to access this resource"}`                           |
> | `405`     | `application/json` |                 | `{"message":"Method not allowed"}`                      |
> | `404`     | `application/json`        |                 | `{"message":"Game not found"}`                          |
> | `500`     | `application/json`        |                 | `{"message":"{reason}"}`                   |
> | `504`     | `application/json`        |                 | `{"message":"Kubernetes Control Server not reachable"}` |

##### Example cURL
`curl --location 'http://localhost:8080/games/5abbf73d-f1bd-4fa5-8c38-5348a23ed465'`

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
> | `401`     | `application/json`        |                                   | `{"message":"invalid token"}`                            |
> | `405`     | `application/json`        |                 | `{"message":"Method not allowed"}`                     |
> | `404`     | `application/json`        |                 | `{"message":"Game not found"}`                         |
> | `500`     | `application/json`        |                 | `{"message":"{reason}"}`                  |
> | `504`     | `application/json`        |                 | `{"message":"Kubernetes Control Server not reachable"}`|

##### Example cURL
`curl --location --request DELETE 'http://localhost:8080/games/5abbf73d-f1bd-4fa5-8c38-5348a23ed465'`

</details>

------------------------------------------------------------------------------------------