## Jak zprovoznit

- týká se to backendu, tj. projekt _DB-server_

- je třeba mít PostgreSQL (například skrze Docker) `docker run -p 5432:5432 --name mydb -e POSTGRES_PASSWORD=mysecretpassword -d postgres`
- connection string se nachází v souboru `.env.git` jako "environment variable" *DATABASE_URL*:
  - `DATABASE_URL="postgresql://postgres:mysecretpassword@localhost:5432/mydb?schema=public"`
  - takže je třeba databázi rozjet na portu **5432**, v ní mít ve schématu *public* databázi *mydb* a heslo k serveru musí být *mysecretpassword*

- prohlížet lze skrze https://www.pgadmin.org/download/pgadmin-4-windows/
- pokud je běžící container s Postgre databází, tak potom se k ní lze připojit na portu 5432 (127.0.0.1) pod jménem postgres a heslem mysecretpassword

--------------------------------

## Jak vložit data do databáze (seed)