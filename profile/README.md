# SIF – Sistema Integrado de Frotas

## 1. Propósito do Sistema

O Sistema Integrado de Frotas (SIF) é uma plataforma desenvolvida para auxiliar prefeituras no gerenciamento de veículos oficiais, permitindo maior controle sobre a utilização da frota, transparência das operações e acompanhamento em tempo real das viagens realizadas.

O sistema possui dois perfis principais de usuários:

- **Motorista:** utiliza um aplicativo móvel para visualizar suas rotas, iniciar e finalizar viagens, registrar ocorrências e compartilhar sua localização durante o percurso.
- **Administrador:** utiliza uma aplicação web para gerenciar veículos, motoristas, acompanhar viagens em andamento, consultar históricos e visualizar informações operacionais da frota.

A arquitetura é baseada em microsserviços, permitindo escalabilidade, desacoplamento entre os módulos e comunicação assíncrona através de mensageria. Entre suas principais funcionalidades estão:

- Cadastro de veículos e motoristas;
- Gerenciamento de viagens;
- Rastreamento em tempo real dos veículos;
- Geração automática de relatórios utilizando Inteligência Artificial;
- Envio de notificações por e-mail;
- Auditoria das operações realizadas no sistema.

O objetivo principal do SIF é substituir processos manuais de controle de veículos por uma solução digital moderna, segura e escalável, reduzindo erros operacionais e aumentando a eficiência da gestão pública.

---

# 2. Tecnologias Utilizadas

O sistema é dividido em diversos componentes, cada um responsável por uma função específica.

| Camada | Tecnologia |
|---------|------------|
| Core Service | TypeScript + Fastify |
| Tracking Service | Go |
| AI Service | Python + FastAPI |
| Notification Service | TypeScript + Fastify |
| Frontend Administrativo | Next.js |
| Aplicativo Mobile | React Native |
| Banco de Dados | PostgreSQL |
| Mensageria | RabbitMQ |
| Containerização | Docker |
| Orquestração Local | Docker Compose |
| Inteligência Artificial | Modelo GPT 5.5 (LLM) |
| Controle de Versão | Git + GitHub |
| CI/CD | GitHub Actions |

### Microsserviços

O projeto é composto pelos seguintes serviços:

- **Core Service**
  - Gerenciamento das regras de negócio;
  - Controle de usuários;
  - Controle de veículos;
  - Controle de viagens;
  - Persistência dos dados.

- **Tracking Service**
  - Recebe a localização enviada pelo aplicativo móvel;
  - Distribui atualizações em tempo real para o painel administrativo.

- **Notification Service**
  - Consome eventos do RabbitMQ;
  - Envia notificações por e-mail aos usuários.

- **Admin Service**
  - Backend for Frontend (BFF) da aplicação web;
  - Comunicação com o Core Service;
  - Consome eventos para atualização em tempo real da interface administrativa.

- **AI Service**
  - Recebe os relatos enviados pelos motoristas ao final das viagens;
  - Utiliza um modelo externo de Inteligência Artificial para gerar relatórios resumidos destinados aos administradores.

---

# 3. Instalação

## Pré-requisitos

Antes da instalação, é necessário possuir:

- Git
- Docker
- Docker Compose
- Node.js 22 ou superior
- PostgreSQL (opcional, caso não utilize Docker)

---

## Clonando o projeto (Faça isso para cada microsserviço) 

```bash
git clone https://github.com/Frota-Facil/<serviço>.git

cd sif
```

---

## Configuração das variáveis de ambiente

Cada repositório possui um arquivo `.env.exemplo`, que deve ser copiado para o arquivo `.env`.

```

---

## Inicializando a infraestrutura

O SIF é composto por microsserviços independentes, cada um hospedado em seu próprio repositório e contendo um `docker-compose.yml` específico.

Para executar o sistema:

1. Clone os repositórios dos serviços necessários.
2. Em cada repositório, execute:

```bash
docker compose up -d
```

> **Observação:** o `Core Service` é responsável por iniciar também o container do RabbitMQ, utilizado na comunicação assíncrona entre os microserviços.

---

## Executando o Frontend Administrativo

```bash
cd admin-app

npm install

npm run dev
```

---

## Executando o Aplicativo Mobile

```bash
cd App-client

npm install

npx expo start
```

---

## Comunicação entre os Serviços

A comunicação ocorre de duas formas:

**Síncrona (HTTP REST)**

- Admin Service → Core Service
- Aplicativo Mobile → Core Service
- Ia Service → Core Service

**Assíncrona (RabbitMQ)**

- Core → Notification Service
- Core → Tracking Service

Essa arquitetura reduz o acoplamento entre os componentes e permite atualizações em tempo real na interface administrativa.

---

## Banco de Dados

O PostgreSQL é utilizado como banco de dados principal do sistema.

As informações armazenadas incluem:

- usuários;
- veículos;
- viagens;
- histórico de solicitações;
- auditoria;

---

## Desenvolvimento

Para desenvolvimento local recomenda-se:

1. Clonar todos os repositórios.
2. Subir PostgreSQL e RabbitMQ utilizando Docker Compose.
3. Executar cada microsserviço individualmente em modo de desenvolvimento.
4. Executar o frontend administrativo.
5. Executar o aplicativo móvel.

---

## Arquitetura Geral

O sistema segue uma arquitetura baseada em microsserviços composta por:

- Aplicativo Mobile;
- Admin Web (Next.js);
- Admin Service (BFF);
- Core Service;
- Tracking Service;
- Notification Service;
- AI Service;
- RabbitMQ;
- PostgreSQL.

Os serviços se comunicam por APIs REST e eventos publicados no broker RabbitMQ, garantindo baixo acoplamento, escalabilidade e facilidade de manutenção. Essa organização está alinhada com o objetivo do projeto de fornecer uma solução digital para gestão de frotas municipais, incluindo rastreamento em tempo real e automação de notificações e relatórios.

---

## Desenvolvedores

- Everton Gean
- João Manoel
- Sara Lima
- Vitor Júnior
