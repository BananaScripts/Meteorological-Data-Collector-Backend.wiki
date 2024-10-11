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

### Prisma
Para o código do _backend_ funcione como o esperado é necessário definir um _schema.prisma_
```
npx prisma generate --schema=<caminho do schema.prisma>
```
O caminho pode variar dependendo da versão do banco de dados, então importante checar antes de aplicar o comando

### Variáveis de ambiente
Defina as seguintes variáveis para o banco de dados.
```
DATABASE_URL = "file:./dev.db"
DIRECT_URL = "file:./dev.db"
```