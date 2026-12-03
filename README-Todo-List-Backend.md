# Todo List Backend

Backend da aplicação **ToDo List**, desenvolvido em Python com FastAPI.
A API oferece cadastro e autenticação de usuários, gerenciamento de
tarefas, recuperação de senha por e-mail, resumo para o painel e
métricas para a página Analytics.

A aplicação foi estruturada em camadas, separando rotas HTTP, serviços,
repositórios, modelos de banco de dados e schemas de entrada e saída.

## Tecnologias utilizadas

  Tecnologia      Utilização
  --------------- -----------------------------------------------
  Python          Linguagem principal
  FastAPI         Criação da API REST e documentação automática
  Uvicorn         Servidor ASGI para executar a aplicação
  SQLAlchemy      ORM e comunicação com o banco de dados
  SQLite          Banco de dados local
  PostgreSQL      Banco de dados compatível para implantação
  Pydantic        Validação dos dados de entrada e saída
  PyJWT           Geração e validação de tokens JWT
  bcrypt          Hash e verificação de senhas
  Pandas          Cálculo das métricas da página Analytics
  Resend          Envio de e-mails de recuperação de senha
  python-dotenv   Leitura das variáveis do arquivo `.env`
  pytest          Dependência disponível para testes

As versões das dependências estão definidas em `requirements.txt`.

## Funcionalidades

### Usuários e autenticação

-   Cadastro de usuários com nome, e-mail e senha.
-   Normalização do e-mail antes de salvar e consultar.
-   Impedimento de cadastro com e-mail já utilizado.
-   Armazenamento da senha em hash com bcrypt, sem salvar a senha
    original.
-   Login com e-mail e senha.
-   Emissão de token JWT após autenticação.
-   Consulta dos dados do usuário autenticado.
-   Proteção das rotas de tarefas por autenticação Bearer.

O token de acesso tem validade configurável. O valor padrão definido no
projeto é de **120 minutos**.

### Recuperação de senha

O processo é dividido em duas etapas:

1.  O usuário solicita um link informando o e-mail cadastrado.
2.  A API gera um token temporário e envia um link para o front-end.
3.  O usuário envia o token recebido e a nova senha.
4.  A API valida o token, altera a senha e marca o token como utilizado.

O token de redefinição tem validade padrão de **30 minutos** e só pode
ser utilizado uma vez. O banco armazena o hash SHA-256 do token, não o
token original.

Quando `RESEND_API_KEY` não está configurada, o conteúdo do e-mail é
exibido no terminal da API, facilitando o desenvolvimento local.

### Gerenciamento de tarefas

Cada tarefa pertence ao usuário autenticado. O identificador do
proprietário é obtido pelo token, e não enviado pelo cliente no corpo da
criação.

Funcionalidades:

-   Criar tarefas.
-   Listar tarefas com filtros.
-   Consultar uma tarefa específica.
-   Atualizar parcialmente uma tarefa.
-   Excluir tarefas.
-   Definir prioridade e prazo.
-   Concluir e reabrir tarefas.
-   Registrar datas de criação, atualização e conclusão.
-   Identificar tarefas atrasadas.

Uma tarefa é criada com status `pendente`. Ao ser concluída, a API
registra a data e hora da conclusão. Ao reabri-la, o registro de
conclusão é removido.

Prioridades aceitas: `baixa`, `media`, `alta` e `urgente`.

Status aceitos: `pendente` e `concluida`.

### Resumo do painel

A rota de resumo retorna, para o usuário autenticado:

-   Total de tarefas.
-   Quantidade de tarefas pendentes.
-   Quantidade de tarefas concluídas.
-   Quantidade de tarefas atrasadas.

Uma tarefa atrasada é aquela que possui prazo anterior à data atual e
ainda está pendente.

### Analytics

A rota de Analytics calcula indicadores a partir das tarefas do usuário,
utilizando Pandas:

-   Total de tarefas.
-   Total de tarefas concluídas.
-   Taxa de conclusão.
-   Quantidade de tarefas concluídas dentro da janela de dias
    solicitada.
-   Quantidade de conclusões por dia.
-   Tarefas pendentes agrupadas por prioridade.
-   Tempo médio entre a criação e a conclusão.
-   Conclusões por dia da semana.
-   Percentual de tarefas concluídas dentro do prazo, considerando
    apenas as que possuem prazo.

A janela de `concluidasPorDia` pode ser configurada pelo parâmetro
`dias`, entre 1 e 90. O padrão é 7 dias.

## Estrutura do projeto

``` text
Todo-List-Backend/
├── app/
│   ├── api/
│   │   ├── routers/
│   │   │   ├── tasks.py
│   │   │   └── usuarios.py
│   │   └── dependencies.py
│   ├── core/
│   │   ├── config.py
│   │   ├── datas.py
│   │   ├── email.py
│   │   ├── exceptions.py
│   │   └── security.py
│   ├── db/
│   │   └── database.py
│   ├── models/
│   │   ├── enums.py
│   │   ├── tarefa.py
│   │   ├── token_redefinicao.py
│   │   └── usuario.py
│   ├── repositories/
│   │   ├── base.py
│   │   ├── tarefa.py
│   │   ├── token_redefinicao.py
│   │   └── usuario.py
│   ├── schemas/
│   │   ├── analytics.py
│   │   ├── base.py
│   │   ├── tarefa.py
│   │   └── usuario.py
│   ├── services/
│   │   ├── analytics.py
│   │   ├── senha.py
│   │   ├── tarefa.py
│   │   └── usuario.py
│   └── main.py
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md
```

### Responsabilidade das pastas

  -----------------------------------------------------------------------
  Pasta/arquivo                       Responsabilidade
  ----------------------------------- -----------------------------------
  `api/routers/`                      Define os endpoints HTTP da API

  `api/dependencies.py`               Monta e injeta sessões, serviços,
                                      autenticação e dependências

  `core/`                             Configurações, segurança, datas,
                                      e-mail e exceções

  `db/`                               Configuração do SQLAlchemy, engine,
                                      sessões e criação das tabelas

  `models/`                           Entidades persistidas no banco e
                                      enums do domínio

  `repositories/`                     Consultas e operações de
                                      persistência

  `schemas/`                          Validação dos dados recebidos e
                                      estrutura das respostas

  `services/`                         Regras de negócio e operações da
                                      aplicação

  `main.py`                           Cria a aplicação FastAPI, registra
                                      rotas, CORS e tratamento de erros
  -----------------------------------------------------------------------

## Como executar localmente

### 1. Pré-requisitos

-   Python instalado.
-   Git, caso queira clonar o repositório.
-   Um terminal para executar os comandos.

### 2. Clonar o repositório

``` bash
git clone URL_DO_REPOSITORIO
cd Todo-List-Backend
```

Substitua `URL_DO_REPOSITORIO` pelo endereço real do repositório.

Se você já possui os arquivos do projeto, entre diretamente na pasta
`Todo-List-Backend`.

### 3. Criar o ambiente virtual

No Windows:

``` bash
python -m venv venv
venv\Scripts\activate
```

No Linux ou macOS:

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Instalar as dependências

``` bash
pip install -r requirements.txt
```

### 5. Configurar as variáveis de ambiente

Crie uma cópia de `.env.example` com o nome `.env`:

No Windows (Prompt de Comando):

``` cmd
copy .env.example .env
```

No PowerShell:

``` powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

``` bash
cp .env.example .env
```

Abra o arquivo `.env` e configure os valores necessários.

#### Variáveis de ambiente

  --------------------------------------------------------------------------------------------
  Variável                       Finalidade              Padrão/observação
  ------------------------------ ----------------------- -------------------------------------
  `DATABASE_URL`                 Endereço de conexão com Obrigatória
                                 o banco                 

  `JWT_SECRET`                   Segredo usado para      Obrigatória; mínimo de 32 caracteres
                                 assinar os JWTs         

  `JWT_EXPIRA_MINUTOS`           Validade do token de    `120`
                                 acesso                  

  `CORS_ORIGINS`                 Origens autorizadas a   Portas locais 5173 e 5174, conforme
                                 acessar a API           configuração

  `RESEND_API_KEY`               Chave da API Resend     Vazia: e-mail exibido no terminal
                                 para envio de e-mails   

  `EMAIL_REMETENTE`              Nome e endereço do      `ToDo List <onboarding@resend.dev>`
                                 remetente               

  `FRONTEND_URL`                 Endereço do front-end   `http://localhost:5173`
                                 usado no link de        
                                 redefinição             

  `REDEFINICAO_EXPIRA_MINUTOS`   Validade do link de     `30`
                                 redefinição de senha    
  --------------------------------------------------------------------------------------------

Gere um segredo JWT seguro com:

``` bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Copie o resultado para `JWT_SECRET`. Não compartilhe esse valor e não o
envie para o Git.

#### Banco de dados SQLite

Para desenvolvimento local, o arquivo `.env.example` já apresenta a
configuração:

``` env
DATABASE_URL=sqlite:///./todo_list.db
```

O SQLAlchemy cria as tabelas durante a inicialização da aplicação, caso
ainda não existam.

#### Banco de dados PostgreSQL

O projeto também está preparado para utilizar PostgreSQL. Configure
`DATABASE_URL` com a URL de conexão fornecida pelo serviço de banco de
dados.

**Atenção à dependência do driver:** o exemplo de configuração do
projeto utiliza o prefixo `postgresql+psycopg://`, enquanto o
`requirements.txt` lista `psycopg2[binary]`. O prefixo `+psycopg`
corresponde ao driver Psycopg 3; para utilizá-lo, é necessário instalar
`psycopg` (versão 3). Se optar por manter `psycopg2[binary]`, ajuste a
URL para o dialeto/driver correspondente. Confira essa compatibilidade
antes de executar com PostgreSQL.

### 6. Iniciar a API

Com o ambiente virtual ativado e o `.env` configurado:

``` bash
uvicorn app.main:app --reload
```

Por padrão, o Uvicorn disponibiliza a aplicação em:

``` text
http://127.0.0.1:8000
```

A opção `--reload` reinicia o servidor automaticamente quando alterações
no código são detectadas. É indicada para desenvolvimento.

### 7. Acessar a documentação

Com o servidor em execução:

-   Documentação interativa Swagger: `http://127.0.0.1:8000/docs`
-   Documentação alternativa ReDoc: `http://127.0.0.1:8000/redoc`
-   Verificação de status: `http://127.0.0.1:8000/`

A documentação Swagger permite visualizar os endpoints, consultar os
schemas e executar requisições.

## Endpoints da API

As rotas abaixo refletem os endpoints registrados no código.

### Status

  -----------------------------------------------------------------------
  Método            Rota              Descrição         Autenticação
  ----------------- ----------------- ----------------- -----------------
  `GET`             `/`               Verifica se a API Não
                                      está no ar e      
                                      informa o caminho 
                                      da documentação   

  -----------------------------------------------------------------------

### Usuários

  -----------------------------------------------------------------------------------
  Método            Rota                          Descrição         Autenticação
  ----------------- ----------------------------- ----------------- -----------------
  `POST`            `/usuarios`                   Cadastra um       Não
                                                  usuário           

  `POST`            `/usuarios/login`             Realiza login e   Não
                                                  retorna token JWT 

  `GET`             `/usuarios/me`                Retorna os dados  Bearer
                                                  do usuário        
                                                  autenticado       

  `POST`            `/usuarios/esqueci-senha`     Solicita link     Não
                                                  para redefinição  
                                                  de senha          

  `POST`            `/usuarios/redefinir-senha`   Define uma nova   Não
                                                  senha usando o    
                                                  token recebido    
  -----------------------------------------------------------------------------------

#### Exemplo: cadastro

`POST /usuarios`

``` json
{
  "nome": "Ana",
  "email": "ana@email.com",
  "senha": "senha123"
}
```

#### Exemplo: login

`POST /usuarios/login`

``` json
{
  "email": "ana@email.com",
  "senha": "senha123"
}
```

O login retorna os dados da sessão, incluindo `accessToken`,
`tokenType`, `expiraEm` e os dados do usuário.

### Tarefas

Todas as rotas `/tasks` exigem autenticação Bearer.

  Método     Rota                   Descrição
  ---------- ---------------------- ---------------------------------------
  `POST`     `/tasks`               Cria uma tarefa
  `GET`      `/tasks`               Lista tarefas com filtros e paginação
  `GET`      `/tasks/resumo`        Retorna os números do painel
  `GET`      `/tasks/analytics`     Retorna as métricas de Analytics
  `GET`      `/tasks/{tarefa_id}`   Consulta uma tarefa específica
  `PATCH`    `/tasks/{tarefa_id}`   Atualiza parcialmente uma tarefa
  `DELETE`   `/tasks/{tarefa_id}`   Exclui uma tarefa

#### Exemplo: criar tarefa

`POST /tasks`

``` json
{
  "titulo": "Estudar Python",
  "prioridade": "alta",
  "prazo": "2026-12-10"
}
```

O campo `prioridade` pode ser omitido; nesse caso, o valor padrão é
`media`. O campo `prazo` também é opcional. O status inicial é sempre
`pendente` e o usuário proprietário é identificado pelo token.

#### Filtros da listagem

`GET /tasks`

  -----------------------------------------------------------------------
  Parâmetro               Tipo                    Descrição
  ----------------------- ----------------------- -----------------------
  `status`                Texto                   Filtra por `pendente`
                                                  ou `concluida`

  `prioridade`            Texto                   Filtra por `baixa`,
                                                  `media`, `alta` ou
                                                  `urgente`

  `prazoAte`              Data                    Retorna tarefas com
                                                  prazo até a data
                                                  informada

  `busca`                 Texto                   Procura texto contido
                                                  no título, sem
                                                  diferenciar maiúsculas
                                                  e minúsculas

  `ordenarPor`            Texto                   Campo de ordenação:
                                                  `criadoEm`, `prazo` ou
                                                  `prioridade`

  `ordem`                 Texto                   Direção: `asc` ou
                                                  `desc`

  `limit`                 Inteiro                 Quantidade máxima de
                                                  resultados; padrão 100,
                                                  mínimo 1 e máximo 1000

  `offset`                Inteiro                 Quantidade de registros
                                                  a ignorar; padrão 0
  -----------------------------------------------------------------------

Exemplo:

``` text
GET /tasks?status=pendente&prioridade=alta&ordenarPor=prazo&ordem=asc&limit=10&offset=0
```

A resposta da listagem inclui o cabeçalho `X-Total-Count`, com o total
de tarefas que correspondem aos filtros, antes da paginação.

#### Exemplo: atualizar tarefa

`PATCH /tasks/1`

``` json
{
  "status": "concluida"
}
```

O PATCH é parcial: envie somente os campos que deseja alterar. Os campos
disponíveis são `titulo`, `status`, `prioridade` e `prazo`.

Para remover uma tarefa:

``` text
DELETE /tasks/1
```

A resposta de sucesso é `204 No Content`.

#### Resumo do painel

`GET /tasks/resumo`

Retorna `total`, `pendentes`, `concluidas` e `atrasadas`.

#### Analytics

`GET /tasks/analytics?dias=7`

O parâmetro `dias` define a janela de análise de conclusões por dia.
Aceita valores de 1 a 90 e utiliza 7 como padrão.

A resposta contém os indicadores descritos na seção
[Analytics](#analytics).

## Como autenticar requisições

1.  Faça login em `POST /usuarios/login`.
2.  Copie o valor de `accessToken` retornado na resposta.
3.  Nas rotas protegidas, envie o token no cabeçalho HTTP:

``` http
Authorization: Bearer SEU_TOKEN_JWT
```

Na interface Swagger (`/docs`), clique em **Authorize** e informe o
token no formato esperado pelo esquema Bearer.

O token é validado pela API em cada requisição protegida. Tokens
expirados, inválidos ou associados a usuários que não existem são
recusados.

## Banco de dados e modelos

O SQLAlchemy é responsável pelo mapeamento entre as classes Python e as
tabelas do banco.

  -----------------------------------------------------------------------
  Modelo                  Tabela                  Finalidade
  ----------------------- ----------------------- -----------------------
  `Usuario`               `usuarios`              Armazena nome, e-mail,
                                                  hash da senha e data de
                                                  criação

  `Tarefa`                `tarefas`               Armazena tarefas,
                                                  proprietário, status,
                                                  prioridade e datas

  `TokenRedefinicao`      `tokens_redefinicao`    Armazena hash, validade
                                                  e utilização dos tokens
                                                  de redefinição
  -----------------------------------------------------------------------

Relacionamentos:

-   Um usuário pode possuir várias tarefas.
-   Cada tarefa pertence a um único usuário.
-   Cada token de redefinição está associado a um usuário.

Na inicialização, `Base.metadata.create_all()` cria as tabelas ausentes.
Esse mecanismo não substitui uma ferramenta de migração de banco de
dados quando o esquema precisa evoluir.

## Validações e respostas de erro

Os schemas Pydantic validam os dados recebidos. Os erros de validação
são respondidos com HTTP `422` e mensagens em português.

Entre as respostas utilizadas pela API estão:

  Código HTTP   Significado
  ------------- ---------------------------------------------
  `201`         Recurso criado
  `204`         Recurso removido sem conteúdo de resposta
  `401`         Autenticação ausente ou inválida
  `403`         Acesso não autorizado
  `404`         Recurso não encontrado
  `409`         Conflito, como e-mail já cadastrado
  `422`         Dados inválidos ou regra de negócio violada

As exceções de domínio ficam em `app/core/exceptions.py`, e o tratamento
central das exceções está em `app/main.py`.

## Integração com o front-end

O CORS é configurado por `CORS_ORIGINS`. Informe as origens completas do
front-end, separadas por vírgula, por exemplo:

``` env
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

O projeto inclui `X-Total-Count` entre os cabeçalhos expostos pelo CORS,
permitindo que o front-end leia o total de registros da listagem.

Os schemas utilizam conversão automática de nomes `snake_case` para
`camelCase` no JSON. Assim, por exemplo, `access_token` é apresentado
como `accessToken`, e `criado_em` como `criadoEm`.

## Segurança

O projeto implementa algumas medidas importantes:

-   Senhas armazenadas com hash bcrypt.
-   Tokens de acesso JWT assinados com HS256.
-   Segredo JWT obrigatório, com pelo menos 32 caracteres.
-   Rotas de tarefas protegidas por autenticação.
-   Verificação de propriedade antes de consultar, alterar ou excluir
    uma tarefa.
-   Tokens de redefinição armazenados no banco somente como hash
    SHA-256.
-   Links de redefinição com validade e uso único.
-   Resposta genérica na solicitação de recuperação para não revelar se
    um e-mail possui cadastro.
-   `.env` listado no `.gitignore`.

**Importante:** nunca publique o arquivo `.env`, tokens, senhas ou
chaves de serviços externos. Em produção, configure origens CORS
específicas e utilize segredos próprios e fortes.

## Testes

O `requirements.txt` inclui `pytest`. Para executar os testes
automatizados, caso estejam presentes no projeto:

``` bash
pytest
```

O ZIP analisado não contém uma pasta de testes automatizados; portanto,
este comando só executará testes se eles forem adicionados ao projeto.

## Observações técnicas

-   A criação automática das tabelas acontece durante a inicialização da
    aplicação.
-   O banco SQLite é adequado para desenvolvimento local; para
    implantação, configure e valide o banco escolhido.
-   O exemplo de URL PostgreSQL e o driver listado nas dependências
    precisam ser alinhados, conforme explicado na configuração.
-   O endpoint de recuperação documenta uma resposta `503` para falha de
    e-mail. No código atual, vale revisar o mapeamento da exceção
    `FalhaNoEnvioDeEmail` no tratamento central de erros para garantir
    que o status efetivamente retornado seja `503`.
-   Também vale revisar a ordem e o mapeamento das exceções em
    `STATUS_POR_ERRO`, pois a classe genérica `ErroDeDominio` aparece
    antes de algumas subclasses que possuem códigos específicos, como
    `AcessoNaoAutorizado`.

## Licença

Nenhuma licença específica foi identificada nos arquivos analisados.
Adicione uma licença ao repositório caso queira definir formalmente as
condições de uso e distribuição do projeto.
