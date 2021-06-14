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



