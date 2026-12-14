
# FlowCRM

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Backend-green)
![Next.js](https://img.shields.io/badge/Next.js-Frontend-black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-red)
![License](https://img.shields.io/badge/License-Proprietary-blue)

## Sobre o projeto

O FlowCRM é uma plataforma de gerenciamento de relacionamento
com clientes (Customer Relationship Management), projetada
para centralizar e organizar operações comerciais.

O sistema tem como objetivo facilitar o gerenciamento de
clientes, negociações, equipes, atividades comerciais e
indicadores de desempenho em um ambiente integrado.

O projeto adota uma arquitetura modular e incremental,
priorizando segurança, qualidade de software, manutenibilidade
e escalabilidade.

## Objetivos

- Centralizar informações comerciais.
- Organizar clientes e negociações.
- Gerenciar etapas do processo de vendas.
- Acompanhar tarefas e retornos.
- Preservar o histórico de atividades.
- Disponibilizar indicadores comerciais.
- Garantir segurança e integridade dos dados.

## Funcionalidades previstas

| Módulo | Responsabilidade |
|---|---|
| Autenticação | Controle de acesso e sessões |
| Equipe | Gerenciamento de usuários e permissões |
| Clientes | Cadastro e acompanhamento de clientes |
| Negociações | Gerenciamento de oportunidades comerciais |
| Pipeline | Controle das etapas de vendas |
| Tarefas | Organização de atividades e retornos |
| Anotações | Registro de informações comerciais |
| Histórico | Rastreabilidade das atividades |
| Visão geral | Indicadores de desempenho comercial |

## Arquitetura

A arquitetura inicial será baseada em um monólito modular,
organizado por domínios de negócio.

O frontend e o backend serão aplicações independentes,
integradas por meio de uma API REST.

```mermaid
flowchart TD
    U[Usuário] --> F[Next.js / React]
    F --> A[REST API]
    A --> S[Spring Security / JWT]
    S --> B[Spring Boot]
    B --> P[JPA / Hibernate]
    P --> D[(SQL Server)]
```

A evolução arquitetural prevê a introdução de serviços
distribuídos, mensageria, processamento de eventos,
orquestração de contêineres e observabilidade.

## Stack tecnológica

### Backend

- Java 21 LTS (versão proposta)
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- Spring Security
- JWT
- Bean Validation
- Maven
- OpenAPI

### Frontend

- HTML5
- CSS3
- JavaScript
- TypeScript
- React
- Next.js
- Tailwind CSS

### Banco de dados

- Microsoft SQL Server
- T-SQL
- Flyway

### Qualidade e testes

- JUnit
- Mockito
- Cucumber
- Testcontainers
- Playwright
- JaCoCo
- SonarQube Community Build
- TDD
- BDD

### Arquitetura distribuída — evolução planejada

- Microsserviços
- Node.js
- Apache Kafka
- Kafka Streams
- Spring Cloud Gateway

### Infraestrutura e DevOps — evolução planejada

- Docker
- Docker Compose
- Kubernetes
- GitHub Actions
- Jenkins
- Nexus Repository
- GitLab CI/CD

### Cloud — evolução planejada

- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)
- OpenShift

A seleção da infraestrutura será realizada conforme
os requisitos técnicos e a viabilidade operacional.

### Observabilidade — evolução planejada

- Spring Boot Actuator
- Micrometer
- Prometheus
- Grafana
- OpenTelemetry

## Estrutura do repositório

Estrutura prevista para a organização do monorepo:

```text
flowcrm/
├── .github/
│   └── workflows/
├── backend/
├── frontend/
├── services/
├── infrastructure/
├── docs/
│   ├── product/
│   ├── requirements/
│   ├── architecture/
│   │   ├── adr/
│   │   └── diagrams/
│   ├── processes/
│   │   └── bpmn/
│   ├── database/
│   ├── api/
│   ├── security/
│   ├── ux/
│   └── testing/
├── labs/
├── scripts/
├── .env.example
├── .gitignore
├── AGENTS.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Documentação

A documentação do projeto será organizada nas seguintes
categorias:

- Visão do produto e Discovery.
- Requisitos funcionais e não funcionais.
- Regras de negócio.
- Modelagem de processos BPMN.
- Arquitetura do sistema.
- Modelo de dados e DER.
- Contratos de API REST e OpenAPI.
- Architecture Decision Records (ADRs).
- Arquitetura de segurança.
- Estratégia de testes.
- Critérios de aceite.
- Infraestrutura e operação.

### Documentos institucionais

| Documento | Finalidade |
|---|---|
| [AGENTS.md](AGENTS.md) | Diretrizes de engenharia |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Padrões de contribuição |
| [SECURITY.md](SECURITY.md) | Política de segurança |
| [CHANGELOG.md](CHANGELOG.md) | Histórico de alterações |
| [LICENSE](LICENSE) | Licenciamento e propriedade intelectual |

## Engenharia de software

O desenvolvimento seguirá práticas de engenharia de software,
incluindo:

- Clean Code.
- Princípios SOLID.
- Arquitetura modular.
- Controle de versionamento.
- Conventional Commits.
- Code Review.
- Testes automatizados.
- Integração contínua.
- Rastreabilidade de requisitos.
- Documentação técnica.
- Segurança desde a concepção.

## Estratégia de desenvolvimento

O projeto adotará um fluxo de desenvolvimento incremental,
orientado por requisitos, regras de negócio, critérios de
aceite e tarefas técnicas.

A estratégia de versionamento será baseada em:

- main: versões estáveis.
- dev: integração do desenvolvimento.
- Branches específicas para tarefas.
- Pull Requests para integração de alterações.
- Commits seguindo Conventional Commits.

## Roadmap

### Planejamento e documentação

- [x] Discovery e levantamento de requisitos.
- [x] Definição do escopo do MVP.
- [x] Modelagem inicial de dados.
- [x] Definição da arquitetura inicial.
- [x] Elaboração da modelagem BPMN.
- [x] Elaboração do contrato inicial da API.
- [ ] Homologação da documentação técnica.
- [ ] Configuração inicial do repositório.
- [ ] Publicação da documentação técnica.

### Desenvolvimento do MVP

- [ ] Desenvolvimento do backend.
- [ ] Implementação do banco de dados.
- [ ] Implementação da segurança.
- [ ] Desenvolvimento do frontend.
- [ ] Integração entre frontend e backend.
- [ ] Testes e homologação do MVP.
- [ ] Conteinerização.

### Evolução arquitetural

- [ ] Evolução para arquitetura distribuída.
- [ ] Implementação de mensageria.
- [ ] Processamento de eventos.
- [ ] Implementação de API Gateway.
- [ ] Orquestração com Kubernetes.
- [ ] Automação de CI/CD.
- [ ] Observabilidade.
- [ ] Avaliação de infraestrutura cloud.
- [ ] Publicação da versão demonstrável.

## Segurança

O FlowCRM adotará princípios de segurança desde a concepção,
considerando autenticação, autorização, proteção de dados,
gerenciamento de vulnerabilidades e rastreabilidade.

As diretrizes de segurança estão disponíveis no documento
[SECURITY.md](SECURITY.md).

## Status do projeto

O FlowCRM encontra-se na fase inicial de estruturação
técnica e desenvolvimento.

As tecnologias e funcionalidades apresentadas neste documento
representam o escopo planejado e não necessariamente recursos
já implementados.

As instruções de instalação e execução serão disponibilizadas
conforme a evolução dos componentes da aplicação.

## Autoria

Desenvolvido por Giovanna Mendes.

[GitHub](https://github.com/agiovannamendes)

## Licenciamento e propriedade intelectual

Copyright © 2026 Giovanna Mendes.

Todos os direitos reservados.

O FlowCRM é um software proprietário, desenvolvido
sob condições restritivas de licenciamento.

A disponibilização pública do código-fonte não
constitui concessão de uma licença de código aberto.

A utilização comercial, reprodução, modificação
e distribuição dependem de autorização expressa
da titular dos direitos, ressalvadas as permissões
previstas em lei e nos termos do GitHub.

Licenças comerciais poderão ser disponibilizadas
mediante acordo específico.

Componentes de terceiros permanecem sujeitos às
suas respectivas licenças.

Consulte o arquivo [LICENSE](LICENSE) para mais
informações.
