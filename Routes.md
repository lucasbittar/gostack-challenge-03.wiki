### Routes ###
#### Sessions ####
| Method | Path | Params | Body | Description |
| ------ | ------ | ------ | ------ | ------ |
| POST | /sessions | - | { email: String, password: String } | Create a session token |

#### Users ####
| Method | Path | Params | Body | Description |
| ------ | ------ | ------ | ------ | ------ |
| POST | /users | - | { name: String, email: String, password: String } | Create a user |
| PUT | /users/:id | id | { name: String, email: String, password: String } | Edit a user |

#### Recipients ####
| Method | Path | Params | Body | Description |
| ------ | ------ | ------ | ------ | ------ |
| POST | /recipients | - | [recipient_object] | Create a recipient |
| GET | /recipients | - | - | Fetch recipients |
| PUT | /recipients/:id | id | [recipient_object] | Edit recipient |

```json
  recipient_object = {
    "name": String,
    "address": String,
    "number": Number,
    "address_2": String,
    "city": String,
    "state": String,
    "zip_code": String
  }
```
