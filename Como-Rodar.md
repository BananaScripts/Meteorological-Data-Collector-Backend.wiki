é iniciar o submodulo:
git submodule init

atualizar pra ele clonar:
git submodule update

e gerar o schema do prisma:
npx prisma generate --schema=./db/src/Database-Prisma/schema.prisma

agora é só rodar:
npm run dev