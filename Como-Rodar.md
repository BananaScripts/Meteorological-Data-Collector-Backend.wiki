## Como rodar o _backend_ localmente

### Dependências do projeto
Instale as dependências:
```
npm install
```
### Configuração do submódulo
- Inicie:
```
git submodule init
```
- Atualize:
```
git submodule update
```
>[!WARNING]
>*Para desenvolvedores é importante checar a _branch_ que o _git submodule_ se encontra de acordo com os padrões definidos pela equipe*

#### Configuração adicional para desenvolvedores:
Caso você seja parte da equipe de desenvolvedores e esteja desenvolvendo uma nova _feature_ integrada com o banco de dados, é importante checar suas necessidades e verificar se vai precisar de uma _branch_ específica do banco de dados, sendo assim, utilize o seguinte comando **na pasta do BD**:
```
git checkout <branch desejada>
```
de forma aplicada ficaria:
```
git checkout development
```

### Prisma
Para o código do _backend_ funcione como o esperado é necessário definir um _schema.prisma_
```
npx prisma generate --schema=<caminho do schema.prisma>
```
dependendo da versão do banco de dados o caminho pode variar, mas o exemplo aplicado ficaria dessa forma:
```
npx prisma generate --schema="./db/src/prisma/schema.prisma"
```
O caminho pode variar dependendo da versão do banco de dados, então importante checar antes de aplicar o comando. É importante dizer também que o comando acima deve ser aplicado no local que o **_node_modules_** se encontra que geralmente é a raiz do projeto.

### Variáveis de ambiente
Defina as seguintes variáveis para o banco de dados.

Em um arquivo .env na pasta raiz do projeto, aplique os seguintes comandos:
```
DATABASE_URL="postgresql://postgres.kwkjauwkoplxiioaqdwd:codeApiSeth%2301@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
DIRECT_URL = "postgresql://postgres.kwkjauwkoplxiioaqdwd:codeApiSeth%2301@aws-0-sa-east-1.pooler.supabase.com:6543/postgres?pgbouncer=true"
```
*AVISO*: após aplicar os comandos no .env, digite o comando do **prisma generate** novamente para ter certeza que ele vai carregar as variáveis.

### Rodar o projeto
Por fim, rode a aplicação usando o comando abaixo:
```
npm run dev
```