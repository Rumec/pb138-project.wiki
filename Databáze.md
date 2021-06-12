## Jak zprovoznit databázi

- týká se to backendu, tj. projekt _DB-server_

- je třeba mít PostgreSQL (například skrze Docker) `docker run -p 5432:5432 --name mydb -e POSTGRES_PASSWORD=mysecretpassword -d postgres`
  - POZOR: toto vytvoří databázový server se jménem `mydb` **(není to jméno databáze)**
- connection string se nachází v souboru `.env` jako "environment variable" *DATABASE_URL*:
  - `DATABASE_URL="postgresql://postgres:mysecretpassword@localhost:5432/mydb?schema=public"`
    - tento connection string typu postgresql definuje/požaduje: ¨
      - databázi `mydb` ve schématu `public`
      - na adrese `localhost:5432`
      - přihlášení: 
        - login `postgres`
        - heslo `mysecretpassword`


- prohlížet lze skrze https://www.pgadmin.org/download/pgadmin-4-windows/
  - ![](https://i.ibb.co/WtPq4KD/js4.png)
  - v tom ideálně vytvořit tu databázi mydb
  - _TODO:_ zjistit, jestli tabulku `mydb` je třeba vůbec takto zakládat, totiž `prisma generate dev` (viz: **_1. Jak založit tabulky_**) podle dokumentace _"generates the database if it does not exist"_
- pokud je běžící container s Postgre databází, tak potom se k ní lze připojit na portu 5432 (127.0.0.1) pod jménem postgres a heslem mysecretpassword

dálší postup: 
_**1. Jak založit tabulky**_ -- toto jednou při vytvoření databáze v počítači
_**2. Jak vložit data do databáze (seed)**_ -- toto opakovat vždy při spuštění

--------------------------------

## Jak založit tabulky (migrace schématu)
- spustit `npm run migrate` (to spustí `migrate` z `package.json` tohoto projektu)
  - alternativně: ![](https://i.ibb.co/d5D0H3j/js3.png)



## Jak vložit data do databáze (seed)
- v package.json spustit `seed`: 
![](https://i.ibb.co/vjGYb50/js2.png)
- to reálně spustí funkci `main()` v `seed.ts`, která v aktuální verzi vymaže stará data a vloží sample data ze souboru `components/all.ts`