Projekt DB-server

- je třeba mít PostgreSQL (například skrze Docker) `docker run -p 5432:5432 --name yourContainerName -e POSTGRES_PASSWORD=mysecretpassword -d postgres`
- connection string se nachází v souboru `.env.git` jako "environment variable" *DATABASE_URL*:
  - `DATABASE_URL="postgresql://postgres:mysecretpassword@localhost:5432/mydb?schema=public"`
  - takže je třeba databázi rozjet na portu **5432**, v ní mít ve schématu *public* databázi *mydb* a heslo k serveru musí být *mysecretpassword*