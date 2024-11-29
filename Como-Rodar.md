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
## Rodar o projeto


Para rodar todos os serviços do Backend, insira o seguinte comando no terminal:
```
npm run dev
```

#### Caso busque rodar um serviço especifico, siga os passos abaixo:

Defina um dos serviços que deseja rodar:

- Database: (Gera o cliente do Prisma, baseado no schema presente no submodulo do prisma)
- Collector: (Incia o seviço que pode receber dados das estações)
- Keeper: (Inicia o serviço de tratamento dos dados presentes no MongoDB)
- Controller: (Inicia o serviço que possui os Cruds de estações, parametros, usúarios e alarmes)
- Simulator: (Incia o envio de dados das estações simulados ao sistema)

>[!WARNING]
>*Para inciar o Controller, primeiro é necessário iniciar o Database  ||  Para inciar o Simulator, primeiro é necessário iniciar o Collector.*

<hr>

#### Tendo definido o serviço, digite o comando referente ao serviço

Serviço Database:

```
npm run dev:Database
```

Serviço Collector:

```
npm run dev:Collector
```

Serviço Controller:

```
npm run dev:Controller
```

Serviço Keeper:

```
npm run dev:Keeper
```

Serviço Simulator:

```
npm run dev:Simulator
```

## Variáveis de ambiente
Para o sistema de login funcionar corretamente:

```
JWT_PASS=secret
```

Para o banco de dados remoto funcionar normalmente, é necessário adicionar os URL's de conexão:

```
DATABASE_URL=""
DIRECT_URL=""
```