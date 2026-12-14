
# FlowCRM — Diretrizes de Contribuição

## 1. Objetivo

Este documento estabelece os padrões de contribuição,
desenvolvimento, versionamento e integração do FlowCRM.

Seu objetivo é garantir consistência, qualidade,
rastreabilidade, segurança e manutenibilidade ao longo
do ciclo de desenvolvimento do projeto.

## 2. Pré-requisitos

O ambiente de desenvolvimento deverá considerar:

- Git
- Java Development Kit (JDK)
- Maven
- Node.js
- npm
- Microsoft SQL Server
- Docker
- Docker Compose
- Editor de código ou IDE

As versões oficiais serão registradas na documentação
técnica conforme a configuração de cada componente.

## 3. Organização do desenvolvimento

O desenvolvimento será orientado por tarefas identificadas
no backlog do projeto.

Cada tarefa deverá possuir:

- Identificador único.
- Objetivo.
- Descrição.
- Dependências.
- Critérios de aceite.
- Prioridade.
- Evidências de validação, quando aplicável.

O escopo de cada alteração deverá permanecer relacionado
à tarefa correspondente.

## 4. Estratégia de branches

O projeto utilizará duas branches permanentes.

### main

Representa as versões estáveis do sistema.

Deverá receber alterações provenientes de versões
revisadas e validadas.

### dev

Representa a branch de integração do desenvolvimento.

Receberá alterações provenientes das branches de tarefas
por meio de Pull Requests.

### Branches de tarefas

Cada tarefa deverá possuir uma branch específica,
criada a partir da branch dev atualizada.

| Prefixo | Finalidade |
|---|---|
| feat/ | Novas funcionalidades |
| fix/ | Correções de defeitos |
| docs/ | Alterações documentais |
| test/ | Criação ou melhoria de testes |
| refactor/ | Refatoração de código |
| chore/ | Configurações e manutenção |
| build/ | Alterações de build |
| ci/ | Integração contínua |
| perf/ | Melhorias de desempenho |

Exemplos:

- feat/flow-064-spring-boot
- feat/flow-024-team-management
- fix/flow-073-client-validation
- docs/flow-042-documentation
- test/flow-118-unit-tests

## 5. Fluxo de desenvolvimento

O fluxo padrão consiste em:

1. Selecionar uma tarefa do backlog.
2. Revisar requisitos e critérios de aceite.
3. Atualizar a branch de integração.
4. Criar uma branch específica para a tarefa.
5. Implementar as alterações.
6. Elaborar ou atualizar os testes aplicáveis.
7. Validar os resultados.
8. Registrar as alterações em commits.
9. Publicar a branch.
10. Abrir um Pull Request.
11. Revisar as alterações.
12. Integrar a branch após aprovação.

A inicialização do repositório constitui uma exceção
ao fluxo normal de branches.

## 6. Padrão de commits

O projeto adotará a convenção Conventional Commits.

Formato:

    type(scope): description

Os commits deverão utilizar mensagens objetivas em inglês.

| Tipo | Finalidade |
|---|---|
| feat | Nova funcionalidade |
| fix | Correção |
| docs | Documentação |
| test | Testes |
| refactor | Refatoração |
| chore | Manutenção |
| build | Build e dependências |
| ci | Integração contínua |
| perf | Desempenho |
| style | Formatação sem alteração de comportamento |

Exemplos:

    chore(project): initialize repository structure
    feat(clients): implement client registration
    fix(auth): reject inactive users
    docs(api): update API contract
    test(tasks): validate overdue tasks
    refactor(opportunities): simplify status validation

Cada commit deverá representar uma alteração coerente.

## 7. Pull Requests

Os Pull Requests deverão apresentar:

- Identificador da tarefa.
- Objetivo da alteração.
- Resumo das modificações.
- Requisitos relacionados.
- Evidências de testes.
- Impactos arquiteturais.
- Impactos de segurança.
- Limitações conhecidas.

### Checklist de revisão

- [ ] A alteração respeita o escopo da tarefa.
- [ ] Os requisitos foram considerados.
- [ ] As regras de negócio foram preservadas.
- [ ] O código segue os padrões do projeto.
- [ ] Os testes aplicáveis foram elaborados.
- [ ] Os testes aplicáveis foram executados.
- [ ] A documentação foi atualizada.
- [ ] Não existem credenciais ou segredos expostos.
- [ ] Os impactos de segurança foram avaliados.
- [ ] Os critérios de aceite foram atendidos.

## 8. Padrões de código

O desenvolvimento deverá considerar:

- Clean Code.
- Princípios SOLID.
- Separação de responsabilidades.
- Baixo acoplamento.
- Alta coesão.
- Nomenclaturas significativas.
- Tratamento adequado de exceções.
- Validação de entradas.
- Reutilização responsável de componentes.

Os padrões específicos de arquitetura e implementação
estão descritos na documentação técnica e no AGENTS.md.

## 9. Testes e qualidade

As alterações deverão incluir os testes aplicáveis ao
seu contexto.

Serão considerados:

- Testes unitários.
- Testes de integração.
- Testes de contrato.
- Testes de segurança.
- Testes de regressão.
- Testes de ponta a ponta.

A cobertura de testes deverá ser acompanhada durante
a evolução do projeto.

Resultados não executados não deverão ser registrados
como testes aprovados.

## 10. Banco de dados

Alterações estruturais deverão ser realizadas por meio
de migrations versionadas com Flyway.

Migrations aplicadas em ambientes compartilhados não
deverão ser modificadas retroativamente.

As alterações deverão preservar:

- Integridade referencial.
- Consistência dos dados.
- Histórico comercial.
- Restrições de domínio.
- Compatibilidade com os contratos da aplicação.

## 11. Segurança

Nenhuma contribuição deverá incluir:

- Senhas.
- Tokens de acesso.
- Chaves privadas.
- Credenciais de banco de dados.
- Segredos de aplicação.
- Dados pessoais reais utilizados em demonstrações.

As configurações sensíveis deverão permanecer externas
ao código-fonte.

Vulnerabilidades deverão ser tratadas conforme as
diretrizes estabelecidas no SECURITY.md.

## 12. Documentação

Alterações que impactem arquitetura, regras de negócio,
contratos ou infraestrutura deverão ser acompanhadas
da atualização dos documentos relacionados.

Decisões arquiteturais relevantes deverão ser registradas
por meio de Architecture Decision Records (ADRs).

A documentação deverá distinguir recursos implementados,
planejados, propostos e validados.

## 13. Licenciamento e custos

O projeto possui orçamento de R$ 0,00.

Dependências, ferramentas e serviços deverão respeitar
suas respectivas condições de licenciamento.

Não deverão ser provisionados recursos faturáveis nem
contratadas ferramentas comerciais.

## 14. Definition of Done

Uma tarefa poderá ser considerada concluída quando:

- Os critérios de aceite forem atendidos.
- As regras de negócio forem respeitadas.
- Os padrões de código forem aplicados.
- Os testes aplicáveis forem aprovados.
- A documentação estiver atualizada.
- Os impactos de segurança forem avaliados.
- As limitações forem registradas.
- As alterações forem revisadas e integradas,
  quando aplicável.

## 15. Governança

Alterações significativas de escopo, arquitetura,
segurança ou tecnologia deverão ser previamente
avaliadas e documentadas.

A evolução do FlowCRM deverá preservar a qualidade
do produto e a rastreabilidade das decisões técnicas.
