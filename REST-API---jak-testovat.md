- je vždy třeba zaslat X-User header
- to znamená, že mimojiné všechny request na REST API požadují "aby byl uživatel přihlášen"
- jako hodnotu X-User header je nutné poslat ID uživatele v databázi (podle funkcionality v `DB-server/index.ts`, kde je deklarován middleware pro předzpracování všech příchozích requestů - kontroluje X-User header a existujícího uživatele podle ID)
  - ID uživatelů jsou 1 až 30 v čistě založené databázi

- jak testovat: programem Postman nebo Insomnia

Dokumentace API:
- zatím v `DB-server/index.ts`