# **Stats**

_**Используйте REST API для получения актуальной статистики сервера**_


***

#### Get stats

<details>
 <summary><code>GET</code> <code><b>/v1/stats</b></code> <code>(Возвращает актуальную статистику сервера)</code></summary>

##### Parameters

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | None      |  required | object (JSON or YAML)   | N/A  |


##### Responses

> | http code     | content-type                      | response                                                            |
> |---------------|-----------------------------------|---------------------------------------------------------------------|
> | `201`         | `text/plain;charset=UTF-8`        | `{"players":0, "maxplayers":100}`                                   |

##### Example cURL

> ```javascript
>  curl -X POST -H "Content-Type: application/json" --data @post.json https://api.stalker-rp.net/v1/stats/
> ```

</details>