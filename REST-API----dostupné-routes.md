Note: **All requests require `X-User header`** with value of user ID else `401 Unauthorized` (except `/api/user/login` and `/api/user/registration`)

----------------------------------------

### GET components
- Retrieves all components of given type
 * If query parameter "category" is provided, filters components of given type by category
- `/api/components/{componentType}?category={categoryName}`
- **componentType** required (_cpu, motherboards, ram, disk, gpu, psu, case, monitor, keyboard, mouse_)
- _**categoryName**_ optional
- Errors:
  - componentType not provided/invalid -> 400 Bad Request with status message

----------------------------------------

### GET orders
-  Loads all orders of current user or only specific number of latest orders if query parameter orderCount is provided.
- `/api/orders?orderCount={count}`
- _**orderCount**_ optional

----------------------------------------

### POST login
-  Logs in a user (checks credentials and returns user object from database by username if password matches)
- `/api/user/login?username={username}&password={password}`
- _**username**_ and _**password**_ required (else HTTP `400 Bad Request`)
  - user with _username_ does not exist ->  HTTP `404 Not Found`
  - password mismatch -> HTTP `401 Unauthorized`

----------------------------------------

### POST registration
-  Registers a new user and returns user object (newly created in the database)
- `/api/user/registration?username={username}&password={password}&passwordConfirm={passwordConfirm}`
- _**username**_, _**password**_ and _**passwordConfirm**_ are required (else HTTP `400 Bad Request`)
  - user with _username_ already exists ->  HTTP `409 Conflict`
  - _password _and _passwordConfirm_ mismatch -> HTTP `422 Unprocessable Entity`

