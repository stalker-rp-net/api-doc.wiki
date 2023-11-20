# **Launcher**

_**Используйте REST API для получения информации необходимой лаунчеру**_


***

#### Get version

<details>
 <summary><code>GET</code> <code><b>/v1/launcher/version</b></code> <code>(Возвращает актуальную версию лаунчера)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `{"version":"0.206"}`                                               |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data @post.json https://api.stalker-rp.net/v1/launcher/version/
> ```

</details>


#### Get information

<details>
 <summary><code>GET</code> <code><b>/v1/launcher/info</b></code> <code>(Возвращает информацию для лаунчера)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `{"big_title":"blablabla", ... and more}`                           |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data @post.json https://api.stalker-rp.net/v1/launcher/info/
> ```

</details>