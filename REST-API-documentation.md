Note: **All requests require `X-User header`** with value of user ID else `401 Unauthorized` (except `/api/user/login` and `/api/user/registration`)

----------------------------------------

### GET components by category
- Retrieves components of all types (+ filtered by category)
  - returns an object containing the following arrays: _cpu, motherboard, ram, disk, gpu, psu, case, monitor, keyboard, mouse_
- `/api/components/{category}`

- _**category**_ required
- Errors:
  - category not provided -> 400 Bad Request with status message _"Component category is not defined in the URL."_
- Output format:
```
  {
  cpu: [  {cpu1}, {cpu2}, ...], 
  gpu: [  {gpu1}, {gpu2}, ... ],
  case: [ {case1}, {case2}], ...,
  ...
  }
```

----------------------------------------

### GET all components
- Retrieves all components of all types
  - returns an object containing the following arrays: _cpu, motherboard, ram, disk, gpu, psu, case, monitor, keyboard, mouse_
- `/api/components`
- Errors:
  - none
- Output format:
```
  {
  cpu: [  {cpu1}, {cpu2}, ...], 
  gpu: [  {gpu1}, {gpu2}, ... ],
  case: [ {case1}, {case2}], ...,
  ...
  }
```

----------------------------------------



### GET orders
-  Loads all orders of current user or only specific number of latest orders if query parameter orderCount is provided.
- `/api/orders?orderCount={count}`
- _**orderCount**_ optional

----------------------------------------

### POST user login
-  Logs in a user (checks credentials and returns user object from database by username if password matches)
- `/api/user/login?username={username}&password={password}`
- Errors:
  - _**username**_ and _**password**_ required (else HTTP `400 Bad Request`)
  - user with _username_ does not exist ->  HTTP `404 Not Found`
  - password mismatch -> HTTP `401 Unauthorized`

----------------------------------------

### POST user registration
-  Registers a new user and returns user object (newly created in the database)
- `/api/user/registration?username={username}&password={password}&passwordConfirm={passwordConfirm}`
- Errors:
  - _**username**_, _**password**_ and _**passwordConfirm**_ are required (else HTTP `400 Bad Request`)
  - user with _username_ already exists ->  HTTP `409 Conflict`
  - _password _and _passwordConfirm_ mismatch -> HTTP `422 Unprocessable Entity`

----------------------------------------

### GET order for recapitulation (with all components included and computer with alll components included)
- `/api/orders/{id}`
- _**TODO fill documentation from JSdoc in code**_

----------------------------------------

### PUT cancel order
- `/api/orders/{id}`
- _**TODO fill documentation from JSdoc in code**_

