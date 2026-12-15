# Cafezin — Sistema para Cafeteria

Aplicação web completa para gerenciamento de pedidos de uma cafeteria. O projeto inclui catálogo de produtos, carrinho, login, pagamento, painel administrativo, estoque, monitoramento e observabilidade.

## Visão geral

O Cafezin foi desenvolvido em PHP com PostgreSQL e uma interface responsiva em HTML e CSS. Também inclui Redis, Prometheus e Grafana para métricas da aplicação.

### Funcionalidades

- Catálogo com seis opções de café
- Login de usuário
- Carrinho de compras
- Pagamento por PIX, cartão ou dinheiro
- Finalização e histórico de pedidos
- Painel administrativo
- Controle de estoque
- Métricas HTTP, banco de dados e pedidos
- Health checks para liveness e readiness
- Logs estruturados com Monolog
- Dashboard e datasource provisionados no Grafana

## Imagens do projeto

<p align="center">
  <img src="./img/home-img.jpg" alt="Página inicial da cafeteria" width="49%">
  <img src="./img/cafe-login2.jpg" alt="Tela de login" width="49%">
</p>

<p align="center">
  <img src="./img/B-cafe.jpg" alt="Ambiente e café da cafeteria" width="49%">
  <img src="./img/about-img.jpg" alt="Sobre o café" width="49%">
</p>

<p align="center">
  <img src="./img/menu-1.png" alt="Capuccino" width="16%">
  <img src="./img/menu-2.png" alt="Mocha" width="16%">
  <img src="./img/menu-3.png" alt="Macchiato" width="16%">
  <img src="./img/menu-4.png" alt="Expresso" width="16%">
  <img src="./img/menu-5.png" alt="Leite e Caramelo" width="16%">
  <img src="./img/menu-6.png" alt="Café Preto" width="16%">
</p>

## Tecnologias

| Categoria | Tecnologias |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP 8.2, Apache |
| Banco de dados | PostgreSQL 16 |
| Cache e métricas | Redis 7 |
| Observabilidade | Prometheus, Grafana, Monolog |
| Containerização | Docker e Docker Compose |
| Dependências PHP | Composer |
| Testes | Jest |

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> A[Aplicação PHP / Apache]
    A --> P[(PostgreSQL)]
    A --> R[(Redis)]
    A -->|Métricas| M[/metrics.php/]
    M --> PR[Prometheus]
    PR --> G[Grafana]
    ADM[pgAdmin] --> P
```

## Pré-requisitos

- Docker
- Docker Compose ou Docker Desktop
- PHP 8.2 ou superior, opcional para execução local
- Composer, opcional para execução local

## Executando com Docker

Na raiz do projeto, execute:

```bash
docker-compose up -d --build
```

Confira o estado dos containers:

```bash
docker-compose ps
```

### Aplicações disponíveis

| Serviço | URL |
|---|---|
| Sistema | http://localhost:8080 |
| Grafana | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| pgAdmin | http://localhost:8081 |
| Métricas da aplicação | http://localhost:8080/metrics.php |
| Health check liveness | http://localhost:8080/health.php?live=1 |
| Health check readiness | http://localhost:8080/health.php |

### Credenciais padrão

| Serviço | Usuário | Senha |
|---|---|---|
| Grafana | `admin` | `cafeteria123` |
| PostgreSQL | `cafeteria` | `cafeteria123` |
| pgAdmin | `admin@cafeteria.com` | `admin123` |

> Altere todas as credenciais antes de usar o projeto em produção.

## Executando sem Docker

Instale as dependências PHP:

```bash
composer install
```

Configure um PostgreSQL compatível e ajuste as variáveis de conexão em `Conexao.php` ou pelas variáveis de ambiente utilizadas pela aplicação.

Inicie o servidor PHP integrado:

```bash
php -S localhost:8000 -t .
```

Acesse: http://localhost:8000

## Populando o estoque

O endpoint de estoque pode inserir os produtos iniciais sem substituir registros existentes:

```bash
curl "http://localhost:8080/api/estoque.php?seed=1"
```

## API de estoque

Base: `/api/estoque.php`

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/estoque.php` | Lista todos os produtos |
| `GET` | `/api/estoque.php?produto=Capuccino` | Busca um produto |
| `POST` | `/api/estoque.php` | Cria ou atualiza um item |
| `PATCH` | `/api/estoque.php?produto=Capuccino` | Ajusta a quantidade |
| `DELETE` | `/api/estoque.php?produto=Capuccino` | Remove um produto |
| `GET` | `/api/estoque.php?seed=1` | Popula o estoque inicial |

Exemplo de criação:

```bash
curl -X POST "http://localhost:8080/api/estoque.php" \
  -H "Content-Type: application/json" \
  -d '{"produto":"Capuccino","quantidade":20}'
```

Exemplo de ajuste:

```bash
curl -X PATCH "http://localhost:8080/api/estoque.php?produto=Capuccino" \
  -H "Content-Type: application/json" \
  -d '{"delta":-1}'
```

## API de pagamentos

A API de pagamentos está disponível em `api/pagamentocontroller.php`.

Métodos de pagamento aceitos pela aplicação:

- PIX
- Cartão
- Dinheiro

## Acessando o PostgreSQL

Consulta direta pelo Docker:

```bash
docker-compose exec db psql -U cafeteria -d Cafeteria \
  -c "SELECT id, produto, quantidade FROM estoque ORDER BY id;"
```

Abrir o terminal interativo:

```bash
docker-compose exec db psql -U cafeteria -d Cafeteria
```

## Testes

Os testes ficam na pasta `cafeteria_test`.

```bash
cd cafeteria_test
npm install
npm test
```

Para gerar o relatório de cobertura:

```bash
npm run test:coverage
```

## Monitoramento

- Prometheus coleta métricas da aplicação a cada cinco segundos
- Redis compartilha e preserva métricas entre requisições PHP
- Grafana usa o Prometheus como datasource
- Métricas incluem requisições HTTP, pedidos, latência e erros de dependências
- Logs JSON são gravados em `logs/`

## Estrutura principal

```text
.
├── api/                 # APIs de estoque e pagamento
├── cafeteria_test/      # Configuração e testes Jest
├── cqrs/                # Comandos, consultas e handlers
├── img/                 # Imagens e ícones da interface
├── infra/               # Configuração do Prometheus e Grafana
├── observability/       # Logs, métricas e resiliência
├── cache/               # Integração com Redis
├── index.html           # Página inicial
├── menu.php             # Cardápio
├── carrinho.php         # Carrinho
├── Pagamento.php        # Pagamento
├── painel.php           # Painel administrativo
├── api/estoque.php      # Gestão de estoque
├── docker-compose.yml   # Infraestrutura dos serviços
└── dockerfile           # Construção da aplicação PHP
```

## Encerrando os containers

```bash
docker-compose down
```

Para remover também os volumes e dados persistidos:

```bash
docker-compose down -v
```
