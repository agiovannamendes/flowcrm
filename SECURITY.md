
# FlowCRM — Política de Segurança

## 1. Objetivo

Esta política estabelece as diretrizes de segurança
aplicáveis ao desenvolvimento, manutenção e operação
do FlowCRM.

O projeto adota princípios de segurança desde a concepção
(Security by Design), considerando a proteção de dados,
a integridade das informações e o controle de acesso
durante todo o ciclo de desenvolvimento.

## 2. Versões suportadas

O FlowCRM encontra-se em desenvolvimento inicial.

Ainda não existem versões estáveis publicadas ou
formalmente homologadas para utilização em produção.

| Versão | Situação | Suporte |
|---|---|---|
| Em desenvolvimento | Ativa | Desenvolvimento |

Esta tabela será atualizada conforme a publicação
de novas versões.

## 3. Princípios de segurança

O desenvolvimento deverá considerar:

- Confidencialidade.
- Integridade.
- Disponibilidade.
- Autenticidade.
- Rastreabilidade.
- Princípio do menor privilégio.
- Defesa em profundidade.
- Segurança desde a concepção.
- Negação de acesso por padrão.

## 4. Comunicação de vulnerabilidades

Vulnerabilidades deverão ser comunicadas de maneira
responsável e preferencialmente privada.

Quando disponível, deverá ser utilizado o recurso
Private Vulnerability Reporting do GitHub.

Na ausência desse recurso, o responsável pelo projeto
deverá ser contatado por um canal privado.

Informações sensíveis sobre vulnerabilidades não deverão
ser publicadas em Issues, Pull Requests ou comentários
públicos antes da avaliação e correção.

O relatório deverá conter, quando aplicável:

- Descrição da vulnerabilidade.
- Componente afetado.
- Versão identificada.
- Impacto potencial.
- Condições necessárias para reprodução.
- Evidências sem exposição de dados sensíveis.
- Recomendações de mitigação.

Testes de segurança deverão ser realizados exclusivamente
em ambientes próprios ou expressamente autorizados.

## 5. Gerenciamento de vulnerabilidades

O tratamento de vulnerabilidades deverá considerar:

1. Recebimento e registro.
2. Avaliação técnica.
3. Classificação de severidade.
4. Identificação dos componentes afetados.
5. Definição da estratégia de correção.
6. Implementação da correção.
7. Testes de segurança e regressão.
8. Publicação da versão corrigida.
9. Registro das evidências.

Vulnerabilidades críticas aplicáveis deverão impedir
a publicação de novas versões até que sejam corrigidas
ou adequadamente mitigadas.

## 6. Autenticação

A autenticação será implementada utilizando Spring Security
e tokens JWT, conforme as decisões arquiteturais aprovadas.

Os controles deverão considerar:

- Validação de credenciais.
- Proteção de senhas por hash adaptativo.
- Validação de usuários ativos.
- Expiração de tokens.
- Validação de assinatura.
- Revogação de sessões.
- Proteção contra tentativas abusivas de autenticação.
- Tratamento seguro de falhas de login.

As políticas específicas de sessão deverão seguir
os registros de decisões arquiteturais do projeto.

## 7. Autorização

O controle de acesso será baseado em perfis e regras
de autorização aplicadas no backend.

Perfis iniciais:

- ADMIN.
- USER.

A autorização deverá considerar:

- Perfil do usuário.
- Operação solicitada.
- Recurso acessado.
- Responsabilidade sobre registros, quando aplicável.
- Situação da conta.
- Regras de negócio.

A interface não deverá ser considerada uma barreira
de segurança suficiente.

## 8. Proteção de credenciais e segredos

É proibido armazenar no repositório:

- Senhas.
- Tokens de autenticação.
- Chaves privadas.
- Credenciais de banco de dados.
- Chaves de assinatura JWT.
- Credenciais de serviços externos.
- Arquivos de configuração contendo segredos.

Configurações sensíveis deverão permanecer externas
ao código-fonte.

O arquivo .env.example deverá conter exclusivamente
variáveis de referência e valores fictícios.

Credenciais expostas deverão ser revogadas ou rotacionadas,
mesmo quando posteriormente removidas do código.

## 9. Segurança da API

A API REST deverá considerar:

- Validação de entradas.
- Autenticação de endpoints protegidos.
- Autorização por operação e recurso.
- Controle de acesso a objetos.
- Tratamento padronizado de erros.
- Proteção contra injeção.
- Controle de tamanho de requisições.
- Limitação de requisições abusivas.
- Configuração adequada de CORS.
- Proteção CSRF conforme a estratégia de autenticação.
- Comunicação HTTPS em ambientes externos.

Respostas de erro não deverão expor informações
internas da aplicação.

## 10. Segurança do banco de dados

A persistência deverá considerar:

- Princípio do menor privilégio.
- Consultas parametrizadas.
- Integridade referencial.
- Controle transacional.
- Proteção das credenciais.
- Migrations versionadas.
- Restrições de acesso à rede.
- Backup e recuperação.
- Preservação dos registros históricos.

O banco de dados não deverá ser exposto publicamente
sem necessidade e sem controles apropriados.

Alterações destrutivas deverão ser previamente
avaliadas e documentadas.

## 11. Proteção de dados

O projeto deverá considerar os princípios aplicáveis
da Lei Geral de Proteção de Dados Pessoais (LGPD).

As práticas deverão incluir:

- Minimização de dados.
- Controle de acesso.
- Limitação de exposição.
- Proteção de informações pessoais.
- Tratamento adequado de registros históricos.
- Avaliação de retenção e descarte.
- Proteção de backups.

Os ambientes de desenvolvimento, testes e demonstração
deverão utilizar dados sintéticos.

Dados pessoais reais ou informações corporativas
confidenciais não deverão integrar o repositório.

Esta política não representa uma certificação
de conformidade com a LGPD.

## 12. Segurança de dependências

As dependências deverão ser avaliadas considerando:

- Origem.
- Manutenção.
- Licenciamento.
- Compatibilidade.
- Vulnerabilidades conhecidas.
- Necessidade de utilização.

Dependências desnecessárias deverão ser evitadas.

Atualizações de segurança deverão ser acompanhadas
por testes de regressão.

## 13. Segurança da infraestrutura

A evolução da infraestrutura deverá considerar:

- Isolamento de serviços.
- Configuração segura de containers.
- Controle de permissões.
- Restrição de portas e interfaces de rede.
- Gerenciamento externo de segredos.
- Imagens de origem confiável.
- Atualização de componentes.
- Proteção das pipelines de CI/CD.
- Monitoramento e observabilidade.

Containers deverão executar com privilégios mínimos
sempre que tecnicamente possível.

## 14. Logs e auditoria

Os registros de atividades deverão permitir
rastreabilidade de operações relevantes.

Os logs não deverão conter:

- Senhas.
- Tokens de acesso.
- Chaves privadas.
- Segredos de aplicação.
- Dados pessoais desnecessários.
- Informações comerciais confidenciais sem justificativa.

Eventos de segurança deverão ser registrados
conforme a estratégia de auditoria do projeto.

## 15. Testes de segurança

A estratégia de testes deverá contemplar:

- Credenciais inválidas.
- Usuários inativos.
- Tokens inválidos e expirados.
- Tokens revogados.
- Acesso sem autenticação.
- Acesso sem autorização.
- Elevação indevida de privilégios.
- Acesso indevido a recursos.
- Manipulação de campos protegidos.
- Validação de entradas.
- Exposição de informações sensíveis.
- Integridade dos registros históricos.

Os resultados deverão ser documentados com evidências.

## 16. Resposta a incidentes

Em caso de incidente de segurança, deverão ser
consideradas as seguintes etapas:

1. Identificação do incidente.
2. Contenção do impacto.
3. Preservação das evidências.
4. Avaliação dos componentes afetados.
5. Revogação ou rotação de credenciais comprometidas.
6. Correção da vulnerabilidade.
7. Validação da recuperação.
8. Registro das causas e medidas preventivas.

## 17. Referências técnicas

A evolução dos controles de segurança deverá considerar:

- OWASP Top 10.
- OWASP API Security Top 10.
- OWASP Application Security Verification Standard.
- Documentação oficial do Spring Security.
- Documentação oficial do Microsoft SQL Server.
- Boas práticas de segurança do GitHub.
- Lei Geral de Proteção de Dados Pessoais.

## 18. Restrições financeiras

O projeto possui orçamento de R$ 0,00.

Ferramentas de análise, monitoramento, auditoria e
segurança deverão utilizar alternativas gratuitas
ou de código aberto, respeitando suas licenças.

Não deverão ser contratados serviços comerciais
ou provisionados recursos faturáveis.

## 19. Manutenção da política

Esta política deverá ser revisada conforme a evolução
da arquitetura, das funcionalidades e da infraestrutura.

A existência deste documento não comprova que todos
os controles descritos estejam implementados.

A efetividade dos controles dependerá de implementação,
testes, revisão e evidências de validação.
