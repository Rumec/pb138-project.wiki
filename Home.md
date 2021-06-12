Jak stáhnout tuto dokumentaci:
- git clone https://github.com/Rumec/pb138-project.wiki.git

--------------------------------------------------


Obecné
- spouštění (ve VS Code) lze vždy skrze soubor `muj-projekt/package.json` 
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
  - ve skutečnosti to podle `DB-server/package.json` spustí příkaz `ts-node-dev --respawn -- ./src/index.ts` pod aliasem *start:dev* 

