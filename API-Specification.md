# THIS PAGE IS WORK IN PROGRESS

This service responds through the RabbitMQ message broker.

* API
  * [`create`](#create)
    * [Request](#request)
    * [Response](#response)
      * [Success](#success)
      * [Failure](#failure)
  * [`read`](#create)
    * [Request](#request-1)
    * [Response](#response-1)
      * [Success](#success-1)
      * [Failure](#failure-1)
  * [`update`](#create)
    * [Request](#request-2)
    * [Response](#response-2)
      * [Success](#success-2)
      * [Failure](#failure-2)
  * [`delete`](#create)
    * [Request](#request-3)
    * [Response](#response-3)
      * [Success](#success-3)
      * [Failure](#failure-3)

## API Details

### `create`

#### Request

|Key|Type|Required|Meaning|
|---|---|---|---|
|`msg_id`|number|☑|Unique identifier for this message, to be included in the reply|
|`msg_intention`|string|☑|`CREATE`|
|`status`|number|☑|`0` - set to 0 on requests, populated on response|
|`name`|string|☑|Name of the venue which should be created|
|`capacity`|number|☑|The maximum capacity of the venue|
|`color|string:format `^#?([0-9A-Fa-f]{3}([0-9A-Fa-f]{3})?)$`||The optional color for the venue|

##### Example

```json
{
    "msg_id": 0,
    "msg_intention": "CREATE",
    "status": 0,
    "name": "Club 603",
    "capacity": 603,
    "color": "#aeaeae"
}
```

#### Response

##### Success

|Key|Type|Required|Meaning|
|---|---|---|---|
|`msg_id`|number|☑|Unique identifier for this message, matches the value in the request|
|`msg_intention`|string|☑|`create`|
|`status`|number|☑|`200`|
|`result`|`string[]`|☑|The newly created venue ID|

###### Example

```json
{
    "msg_id": 0,
    "msg_intention": "CREATE",
    "status": 200,
    "result": [
        "a9984fa3-8212-48e8-8d31-d6fa60da3982"
    ]
}
```

##### Failure

|Key|Type|Required|Meaning|
|---|---|---|---|
|`msg_id`|number|☑|Unique identifier for this message, matches the value in the request|
|`msg_intention`|string|☑|`create`|
|`status`|number|☑|Error code|

###### Example

```json
{
    "msg_id": 0,
    "msg_intention": "CREATE",
    "status": 500
}
```

### `delete`

#### Request

##### Example
```json

```

#### Response

##### Success

###### Example
```json

```

##### Failure

###### Example
```json

```