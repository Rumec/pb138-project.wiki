Všechny requesty:
`X-User header` (posílá se v něm UserId) - povinný (jinak `401 Unauthorized`)

### - GET komponenty
 - `/api/components/{componentType}?category={categoryName}`
 - **componentType** required (_cpu, motherboards, ram, disk, gpu, psu, case, monitor, keyboard, mouse_)
 - _**categoryName**_ optional

 Errors:
 componentType not provided/invalid -> 400 Bad Request with status message

