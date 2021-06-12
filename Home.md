Obecné
- spouštění lze vždy skrze `muj-projekt/package.json` 
- `npm i`, tj. `npm install` stáhne a zkontroluje všechny závislosti (balíčky/packages)

Frontend
- VS Code:
- rightclick `pc-configurator-app` 
- Open in integrated terminal
- **npm run start**
-- pozn. to je to stejné, jako když se v `pc-configurator-app/package.json` 
klikne na *Debug* tady a pak *start*
![](https://i.ibb.co/THr1CYY/wiki1.png)

Backend
- to samé akorát **npm run start:dev** to spustí v *developer* režimu (asi tam budou nějaké výpisy navíc nebo tak)
  - ve skutečnosti to udělá to, že podle `DB-server/package.json` to spustí pod aliasem *start:dev* příkaz `ts-node-dev --respawn -- ./src/index.ts`",

