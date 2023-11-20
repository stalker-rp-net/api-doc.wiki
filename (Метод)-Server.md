# **Server**

_**Используйте REST API для получения информации о сервере**_


***

#### Get main server IP

<details>
 <summary><code>GET</code> <code><b>/v1/server/ip</b></code> <code>(Возвращает IP основного сервера)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `application/json`                | `{"ip":"127.0.0.1", "port":7777}`                                   |
> | `400`         | `application/json`                | `{"error":"Invalid request method. Required POST."}`                |
> | `400`         | `application/json`                | `{"error":"API-key isnt passed. Check it."}`                        |
> | `400`         | `application/json`                | `{"error":"Passed API-key isnt exists."}`                           |
> | `400`         | `application/json`                | `{"error":"Passed API-key is expired."}`                            |
> | `400`         | `application/json`                | `{"error":"Passed API-key is expired."}`                            |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data "api-key=xxxx-xxxx-xxxx-xxxx" https://api.stalker-rp.net/v1/server/ip/
> ```

</details>


#### Get test server IP

<details>
 <summary><code>GET</code> <code><b>/v1/server/ip2</b></code> <code>(Возвращает IP тестового сервера)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `application/json`                | `{"ip":"127.0.0.1", "port":7777}`                                   |
> | `400`         | `application/json`                | `{"error":"Invalid request method. Required POST."}`                |
> | `400`         | `application/json`                | `{"error":"API-key isnt passed. Check it."}`                        |
> | `400`         | `application/json`                | `{"error":"Passed API-key isnt exists."}`                           |
> | `400`         | `application/json`                | `{"error":"Passed API-key is expired."}`                            |
> | `400`         | `application/json`                | `{"error":"Passed API-key is expired."}`                            |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data "api-key=xxxx-xxxx-xxxx-xxxx" https://api.stalker-rp.net/v1/server/ip2/
> ```

</details>