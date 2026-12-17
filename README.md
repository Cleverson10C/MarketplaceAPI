# 🛒 Marketplace API

<p align="center">
  <a href="docs/images/marketplace.webp"><img src="docs/images/marketplace.webp" alt="Documentação interativa dos endpoints da Marketplace API" width="47%"></a>
  <a href="docs/images/marketplace-endpoint.webp"><img src="docs/images/marketplace-endpoint.webp" alt="Documentação do endpoint de catálogo da Marketplace API" width="47%"></a>
</p>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00796B?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-A52A2A?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-236A97?style=for-the-badge&logo=pytest&logoColor=white)

## 📋 Sobre o projeto

A **Marketplace API** é o back-end para uma operação de venda de produtos. Ela reúne cadastro de usuários, catálogo, controle de estoque e criação de pedidos. Uma loja virtual ou um painel administrativo pode consumir a API para consultar produtos, verificar a disponibilidade e registrar compras com baixa de estoque na mesma operação.

### Como funciona na prática

1. **Monte o catálogo.** Cadastre produtos com nome, preço, quantidade inicial e estoque mínimo. A consulta ao catálogo é pública. O cadastro, a edição e a exclusão de produtos exigem login.
2. **Controle o estoque.** Registre entradas, saídas e ajustes de saldo. O histórico de cada produto mostra a quantidade antes e depois da movimentação. A API também permite consultar os produtos que atingiram o estoque mínimo ou ficaram abaixo dele.
3. **Registre um pedido.** Um usuário autenticado envia os produtos e as quantidades. A API verifica se os itens existem e se há saldo suficiente. Ao criar o pedido, calcula o total com os preços cadastrados, registra o preço unitário de cada item e grava a baixa de estoque no mesmo commit do pedido. Se faltar estoque, retorna um erro de conflito (HTTP 409).
4. **Consulte o histórico do produto.** É possível registrar eventos com status, localização e observação. A criação de um pedido também gera um evento de rastreamento para cada item, vinculando a saída ao número do pedido.

### Como o sistema é construído

A API foi desenvolvida em **Python com FastAPI**. O **Pydantic** valida os dados de entrada, o **SQLAlchemy** persiste os registros no **PostgreSQL** e o **Alembic** gerencia as migrações do banco. O login emite um token **JWT** para as rotas protegidas. A listagem e a exclusão administrativas de usuários exigem o perfil de administrador.

Com o servidor em execução, o **Swagger UI** em `/docs` permite explorar as rotas, conferir os campos esperados e testar as operações.

## 🧭 Sumário

1. Visão geral
2. Stack e arquitetura
3. Estrutura de pastas
4. Requisitos
5. Configuração do ambiente
6. Como executar
7. Autenticação e autorização
8. Regras de negócio
9. Endpoints
10. Exemplos de uso (curl)
11. Testes
12. Observabilidade (logs)
13. Solução de problemas
14. Próximos passos recomendados

## 🧩 Contexto e aplicação

Este projeto modela um fluxo real de operação de mercado:
- produto nasce com quantidade inicial em estoque;
- toda movimentação de estoque é registrada (`entrada`, `saida`, `ajuste`);
- pedido só é criado se houver estoque suficiente;
- ao concluir pedido, o estoque é baixado automaticamente.

## Stack e arquitetura

- `FastAPI` para API HTTP.
- `SQLAlchemy` para ORM e acesso a banco.
- `PostgreSQL` como banco principal.
- `python-jose` para JWT.
- `passlib` para hash de senha.
- `pytest` para testes.
- `alembic` para migrações de banco.

Arquitetura em camadas:
- `api/routes`: camada HTTP (validação de entrada, status code, resposta).
- `repositorios`: regras de persistência e parte da regra de negócio.
- `models`: entidades SQLAlchemy.
- `schemas`: contratos de entrada/saída (Pydantic).
- `core`: autenticação, token, configurações e dependências.
- `banco`: engine/sessão/base do SQLAlchemy.

## 🗂️ Estrutura do projeto

```text
MarketplaceAPI/
├── .env.example                     # Modelo das variáveis de configuração
├── alembic.ini                      # Configuração das migrações
├── alembic/                         # Scripts de migração do banco de dados
├── app/                             # Pacote principal da API
│   ├── main.py                      # Inicialização do FastAPI e registro das rotas
│   ├── api/                         # Camada HTTP da aplicação
│   │   └── routes/                  # Endpoints agrupados por recurso
│   │       ├── aut_rotas.py         # Cadastro, login e gerenciamento de usuários
│   │       ├── rotas_produto.py     # Catálogo, estoque e rastreamento de produtos
│   │       └── rotas_pedido.py      # Criação de pedidos
│   ├── banco/                       # Conexão e sessão do banco de dados
│   │   └── session.py               # Configuração do SQLAlchemy
│   ├── core/                        # Configurações, autenticação e logs
│   │   ├── config.py                # Leitura das configurações de ambiente
│   │   ├── dependencies.py          # Dependências de autenticação e autorização
│   │   ├── logging_config.py        # Configuração dos logs da API
│   │   ├── seguranca.py             # Proteção e verificação de senhas
│   │   └── token.py                 # Geração de tokens JWT
│   ├── models/                      # Entidades SQLAlchemy de usuários, produtos, pedidos e estoque
│   │   └── rastreamento_produto.py  # Modelo dos eventos de rastreamento de produtos
│   ├── repositories/                # Operações que leem ou gravam no banco
│   │   ├── usuario_repository.py    # Persistência dos usuários
│   │   ├── repositorio_produto.py   # Persistência de produtos e movimentações de estoque
│   │   └── pedido_repository.py     # Gravação do pedido e baixa do estoque
│   └── schemas/                     # Validação e formato das requisições e respostas
├── tests/                           # Configuração e testes da API
│   └── test_api.py                  # Testes de integração das rotas
├── docs/                            # Arquivos de apoio à documentação
│   └── images/                      # Capturas do Swagger exibidas no README
├── requirements.txt                 # Dependências do projeto
└── README.md                        # Documentação do projeto
```

## 📦 Requisitos

- Python `3.11+`
- pip

## Configuração do ambiente

1. Criar e ativar ambiente virtual:

```bash
python -m venv venv
venv\Scripts\activate
```

2. Instalar dependências:

```bash
pip install -r requirements.txt
```

3. Configurar variáveis de ambiente:

Copie `.env.example` para `.env` e ajuste conforme necessário.

Variáveis disponíveis:
- `SECRET_KEY`: chave JWT.
- `ALGORITHM`: algoritmo JWT (ex.: `HS256`).
- `ACCESS_TOKEN_EXPIRE_HOURS`: expiração do token em horas.
- `DATABASE_URL`: URL de conexão com o banco. Exemplo: `postgresql+psycopg2://USUARIO:SENHA@localhost:5432/marketplace_api`.
- `LOG_LEVEL`: nível de log (`DEBUG`, `INFO`, `WARNING`, `ERROR`).

## 🚀 Como executar

```bash
uvicorn app.main:app --reload
```

Acesse:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## 🔐 Autenticação e autorização

### Fluxo JWT

1. Criar conta em `POST /auth/registro`.
2. Fazer login em `POST /auth/login`.
3. Usar token Bearer no header:

```http
Authorization: Bearer <access_token>
```

### Perfis

- `usuario`: perfil padrão.
- `admin`: necessário para listagem/deleção administrativa de usuários.

## Regras de negócio

### Produtos

- Criação de produto exige:
  - `nome` não vazio;
  - `preco > 0`;
  - `quantidade >= 0`;
  - `estoque_minimo >= 0`.
- Quantidade inicial define o estoque inicial.
- Se `quantidade > 0`, é criado um movimento de estoque do tipo `entrada`.

### Estoque

- Tipos de movimento:
  - `entrada`: soma estoque.
  - `saida`: reduz estoque (exige saldo suficiente).
  - `ajuste`: define estoque para valor exato informado.
- Toda operação gera histórico em `movimentos_estoque`.

### Pedidos

- Só usuário autenticado cria pedido.
- Cada item precisa de `produto_id` válido e `quantidade > 0`.
- Se produto não existir: `404`.
- Se estoque for insuficiente: `409`.
- Em sucesso, o estoque é baixado automaticamente.

## 🔌 Endpoints

### Saúde

- `GET /`

### Autenticação e usuários (`/auth`)

- `POST /auth/registro`
- `POST /auth/login`
- `GET /auth/me`
- `DELETE /auth/me`
- `GET /auth/usuarios` (admin)
- `DELETE /auth/usuarios/{usuario_id}` (admin)

### Produtos (`/products`)

- `POST /products/`
- `GET /products/`
- `GET /products/{produto_id}`
- `PUT /products/{produto_id}`
- `DELETE /products/{produto_id}`
- `POST /products/{produto_id}/estoque`
- `GET /products/{produto_id}/estoque/movimentos`
- `GET /products/estoque/alertas`
- `POST /products/{produto_id}/rastreamentos`
- `GET /products/{produto_id}/rastreamentos`

### Pedidos (`/pedidos`)

- `POST /pedidos/`

## Exemplos de uso (curl)

### 1. Registrar usuário

```bash
curl -X POST "http://127.0.0.1:8000/auth/registro" ^
  -H "Content-Type: application/json" ^
  -d "{\"email\":\"user@teste.com\",\"senha\":\"123456\"}"
```

### 2. Login

```bash
curl -X POST "http://127.0.0.1:8000/auth/login" ^
  -H "Content-Type: application/json" ^
  -d "{\"email\":\"user@teste.com\",\"senha\":\"123456\"}"
```

Resposta esperada:

```json
{
  "access_token": "JWT_AQUI",
  "token_type": "bearer"
}
```

### 3. Criar produto com estoque inicial

```bash
curl -X POST "http://127.0.0.1:8000/products/" ^
  -H "Authorization: Bearer JWT_AQUI" ^
  -H "Content-Type: application/json" ^
  -d "{\"nome\":\"Arroz 5kg\",\"preco\":29.9,\"quantidade\":40,\"estoque_minimo\":10}"
```

### 4. Movimentar estoque

```bash
curl -X POST "http://127.0.0.1:8000/products/1/estoque" ^
  -H "Authorization: Bearer JWT_AQUI" ^
  -H "Content-Type: application/json" ^
  -d "{\"tipo\":\"saida\",\"quantidade\":3}"
```

### 5. Criar pedido

```bash
curl -X POST "http://127.0.0.1:8000/pedidos/" ^
  -H "Authorization: Bearer JWT_AQUI" ^
  -H "Content-Type: application/json" ^
  -d "{\"itens\":[{\"produto_id\":1,\"quantidade\":2},{\"produto_id\":2,\"quantidade\":1}]}"
```

## 🧪 Testes

Executar:

```bash
pytest -q
```

Escolha de banco de testes:
- Padrão (isolado): usa `TEST_DATABASE_URL` (fallback `sqlite:///./test_suite.db`).
- Forçar uso do mesmo banco da API (`DATABASE_URL`): defina `TEST_USE_MAIN_DB=true`.

Exemplos (PowerShell):

```powershell
$env:TEST_USE_MAIN_DB="true"; pytest -q
```

```powershell
$env:TEST_DATABASE_URL="sqlite:///./test_suite.db"; pytest -q
```

Cobertura funcional atual dos testes:
- registro e login;
- proteção de rotas sem token;
- CRUD de produtos;
- validação de nome/preço de produto;
- criação de pedido com cálculo de total;
- pedido com produto inexistente;
- movimentação de estoque e baixa automática no pedido.
- alerta de produtos abaixo do estoque mínimo.

## Migrações com Alembic

Estrutura adicionada:
- `alembic.ini`
- `alembic/env.py`
- `alembic/versions/20260523_0001_initial_schema.py`

Comandos úteis:

```bash
alembic upgrade head
alembic downgrade -1
alembic revision --autogenerate -m "descricao_da_migracao"
```

Observação:
- Em ambiente novo, prefira `alembic upgrade head` em vez de depender de `create_all`.

## Observabilidade (logs)

Logs implementados:
- middleware HTTP com método, rota, status e latência;
- logs de autenticação (registro/login/situações inválidas).

Configuração via `LOG_LEVEL` no `.env`.

## Solução de problemas

### Erro após alterar modelos

Mudanças de schema não devem ser aplicadas com `create_all` em ambientes reais.

Opções:
- aplicar migração com `alembic upgrade head`;
- criar nova revisão com `alembic revision --autogenerate -m "descricao_da_migracao"`.

### `401 Token inválido`

- Verifique se enviou `Authorization: Bearer <token>`.
- Confirme `SECRET_KEY` e `ALGORITHM` compatíveis com o token gerado.

### `409 Estoque insuficiente`

- Faça entrada/ajuste de estoque antes de criar pedido.

## 🔮 Próximos passos recomendados

1. Refinar permissões para operações de estoque (ex.: restrito a admin/operador).
2. Evoluir testes para cenários de concorrência de estoque.

Projeto desenvolvido por:
Cleverson/10C

## 👨‍💻 Desenvolvedor

**Cleverson dos Passos**

[![GitHub](https://img.shields.io/badge/GitHub-Cleverson10C-24292F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Cleverson10C)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-www.cleversondev.com.br-0F766E?style=for-the-badge)](https://www.cleversondev.com.br/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Cleverson%20dos%20Passos-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/cleverson-dos-passos/)
