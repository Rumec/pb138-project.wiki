## Jak zprovoznit databázi

- týká se to backendu, tj. projekt _DB-server_

- je třeba mít nainstalovaný databázový server typu PostgreSQL
  - instalace skrze Docker: `docker run -p 5432:5432 --name pc-configurator-db-server -e POSTGRES_PASSWORD=mypassword -d postgres`
      - toto vytvoří default databázi `postgres`
      - použije se default login `postgres`
    - výsledek by měl vypadat takto (Docker desktop): 
      - ![](https://i.ibb.co/q7X1kdk/js6.png)
      - alternativně lze zkontrolvat pomocí příkazu `docker ps` _(Process Status)_, který vypíše kontejnery

- connection string se nachází v souboru `.env` jako "environment variable" *DATABASE_URL*:
  - tento connection string se načítá do souboru `schema.prisma` z tohoto souboru `.env` voláním `env("DATABASE_URL")`
  - `DATABASE_URL="postgresql://postgres:mypassword@localhost:5432/pc-configurator-db?schema=public"`
    - tento connection string typu postgresql definuje/požaduje: ¨
      - databázi `pc-configurator-db`
      - ve schématu `public` (nemusí se uvést, `public` je default)
      - na adrese `localhost:5432` (_`127.0.0.1:5432`_)
      - přihlášení: 
        - login `postgres`
        - heslo `mypassword`


- prohlížet lze skrze program **pgAdmin** (https://www.pgadmin.org/download/pgadmin-4-windows/)
  - POZOR: Create znamená "Připojit se k ..."
    - ![](https://i.ibb.co/NrF0Vpv/js5.png)
  - ![](https://i.ibb.co/WtPq4KD/js4.png)
  - v tom ideálně vytvořit tu databázi mydb
  - _TODO:_ zjistit, jestli tabulku `mydb` je třeba vůbec takto zakládat, totiž `prisma generate dev` (viz: **_1. Jak založit tabulky_**) podle dokumentace _"generates the database if it does not exist"_
- pokud je běžící container s Postgre databází, tak potom se k ní lze připojit na portu 5432 (127.0.0.1) pod jménem postgres a heslem mysecretpassword

dálší postup: 
_**1. Jak založit tabulky**_ -- toto jednou při vytvoření databáze v počítači
_**2. Jak vložit data do databáze (seed)**_ -- toto opakovat vždy při spuštění

--------------------------------

## Jak založit tabulky a databázi (migrace schématu)
- spustit `npm run migrate` (to spustí `migrate` z `package.json` tohoto projektu)
  - alternativně: ![](https://i.ibb.co/d5D0H3j/js3.png)
  - toto založí databázi, pokud neexistuje (`prisma generate dev` _"generates the database if it does not exist"_)



## Jak vložit data do databáze (seed)
- v package.json spustit `seed`: 
![](https://i.ibb.co/vjGYb50/js2.png)
- to reálně spustí funkci `main()` v `seed.ts`, která v aktuální verzi vymaže stará data a vloží sample data ze souboru `components/all.ts`