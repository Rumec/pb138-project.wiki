## Environment variable `DATABASE_URL` not found:
- spustit `prisma generate` _(TODO: **proč?**)_
  - to vytvoří jakéhosi _prisma klienta_ **(co to je?)** podle souboru `prisma/schema.prisma`
  - pracuje to podle aktuální verze souboru `prisma/schema.prisma`, takže pokud tam je connection string přímo a ne skrze environment variable, tak ho to použije

Nelze spustit prisma generate
- nainstalovat `npm install --global prisma`

Nelze spustit `prisma.ps1` skript, protože není digitálně podepsán:
- smazat tento soubor a spustit znovu `prisma generate` (tentokrát projde)

------------------------------------------------------------------------