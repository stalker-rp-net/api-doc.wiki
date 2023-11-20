# **Account**

_**Используйте REST API для получения информации о игроках**_


***

#### Get account info

<details>
 <summary><code>POST</code> <code><b>/v1/account/info/:login</b></code> <code>(Возвращает информацию об игроке)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | login     |  required | QUERY                   | Логин аккаунта                                                        |
> | api-key   |  required | POST                    | API-key                                                               |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `application/json`                | `{"id":1, ... and more info }`                                      |
> | `400`         | `application/json`                | `{"error":"Required account by passed params not found."}`          |
> | `400`         | `application/json`                | `{"error":"Invalid request method. Required POST."}`                |
> | `400`         | `application/json`                | `{"error":"API-key isnt passed. Check it."}`                        |
> | `400`         | `application/json`                | `{"error":"Passed API-key isnt exists."}`                           |
> | `400`         | `application/json`                | `{"error":"Passed API-key is expired."}`                            |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data "api-key=xxxx-xxxx-xxxx-xxxx" https://api.stalker-rp.net/v1/account/info/savvin
> ```

</details>