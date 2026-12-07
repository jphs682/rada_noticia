# 10. Painel administrativo

## 10.1. Objetivo

O painel administrativo será a área restrita de operação e gestão do Radar de Notícias. Seu objetivo é permitir o controle da plataforma sem depender de alterações manuais no banco de dados ou no código para tarefas administrativas rotineiras.

O painel será uma interface do frontend consumindo endpoints administrativos do backend. Toda autenticação, autorização, validação e execução de ações será realizada no servidor.

## 10.2. Decisões aprovadas

| Tema | Decisão |
|---|---|
| Nível de controle | Completo, abrangendo os módulos administrativos previstos |
| Gerenciamento de usuários | Administradores autorizados poderão gerenciar contas |
| Modo de manutenção | Sim, com aviso público e acesso administrativo preservado |
| Auditoria | Registrar todas as ações administrativas |

Controle completo significa que a plataforma terá capacidade administrativa abrangente. Não significa conceder todas as permissões a qualquer pessoa com acesso ao painel: cada administrador terá somente as permissões correspondentes ao seu papel.

## 10.3. Módulos do painel

### Visão geral

Apresentar indicadores operacionais e atalhos para tarefas administrativas, como:
- total de usuários e usuários ativos;
- distribuição de contas por plano;
- quantidade de notícias armazenadas;
- situação das fontes e provedores;
- últimas execuções de coleta e respectivos resultados;
- notificações e entregas de e-mail;
- alertas de falhas e serviços indisponíveis;
- estado atual do modo de manutenção.

Os indicadores deverão ser calculados a partir de dados persistidos e não poderão expor informações privadas desnecessárias.

### Gerenciamento de usuários

Permitir:
- listar, pesquisar e filtrar usuários;
- consultar dados cadastrais e situação da conta;
- bloquear e desbloquear contas;
- consultar plano e situação da assinatura;
- alterar o plano de uma conta, conforme permissão;
- consultar informações de suporte e histórico administrativo relacionado.

Regras:
- nunca exibir senha, hash de senha, tokens ou segredos;
- exigir confirmação para ações que alterem o acesso;
- registrar alterações de plano e bloqueios na auditoria;
- impedir que um administrador remova ou rebaixe a própria conta de forma a perder o último acesso administrativo principal;
- aplicar autorização no backend, independentemente dos controles da interface.

### Gerenciamento de notícias

Permitir consultar notícias armazenadas, pesquisar duplicidades, verificar metadados, identificar a fonte e acompanhar a data de coleta.

Qualquer ação de ocultar, corrigir ou remover registros deverá respeitar os direitos e os termos dos provedores, preservar a integridade dos relacionamentos e gerar registro de auditoria quando executada por administrador. O painel não deverá oferecer republicação de conteúdo integral sem autorização.

### Provedores e fontes

Permitir:
- consultar provedores cadastrados;
- visualizar estado operacional, última coleta e erros recentes;
- habilitar ou desabilitar uma integração, quando tecnicamente permitido;
- ajustar parâmetros operacionais não secretos;
- consultar limites e consumo registrados;
- executar ou solicitar uma coleta manual, se a operação estiver habilitada e protegida.

Chaves de API e credenciais não deverão ser exibidas. A configuração de segredos ocorrerá por mecanismo seguro no ambiente de execução, nunca por exposição no painel ou no repositório.

### Gerenciamento de planos

Permitir consultar e administrar os planos Gratuito, Plus, Pro e Elite, incluindo:
- nome e descrição;
- preço de referência;
- limites de monitoramentos e palavras-chave;
- cotas de e-mail;
- período de histórico;
- recursos habilitados;
- situação do plano.

Os limites deverão ser configuráveis no backend e validados pelo servidor. Alterações em preços, cotas ou recursos deverão ser auditadas.

Os valores definidos no Documento 09 são referências de planejamento. A administração de planos não representa, por si só, a implementação de cobrança ou integração com um gateway de pagamento.

### Notificações e entregas

Permitir acompanhar notificações internas e entregas de e-mail, consultar status, tentativas e falhas, além de indicadores de entrega. Reprocessamentos deverão ser controlados e idempotentes para evitar mensagens duplicadas.

### Relatórios e indicadores

Apresentar informações agregadas sobre:
- crescimento de usuários;
- distribuição de planos;
- notícias coletadas por período e provedor;
- desempenho e falhas das coletas;
- consumo de cotas;
- notificações e e-mails enviados;
- utilização dos recursos.

Relatórios não deverão expor dados privados de monitoramento de usuários sem necessidade e autorização.

### Segurança e auditoria

Disponibilizar consulta aos registros de auditoria com filtros por administrador, ação, recurso, período e resultado. O acesso aos registros será restrito e as entradas deverão ser protegidas contra alteração indevida.

### Configurações gerais

Permitir administrar configurações funcionais não secretas, como parâmetros de operação, textos de aviso e preferências gerais. Segredos, senhas, tokens e chaves de provedores não serão armazenados em configurações editáveis comuns nem exibidos na interface.

## 10.4. Papéis administrativos

A proposta inicial terá três níveis:

| Papel | Responsabilidades |
|---|---|
| Administrador principal | Controle completo, gestão de administradores, papéis e permissões |
| Administrador operacional | Notícias, provedores, coletas, notificações e indicadores operacionais |
| Administrador de suporte | Consulta de usuários, suporte e bloqueio/desbloqueio quando autorizado |

As permissões serão verificadas no backend. A matriz detalhada de permissões será definida durante a implementação de autenticação e autorização. O sistema deverá manter pelo menos um administrador principal ativo.

## 10.5. Modo de manutenção

O sistema terá um modo de manutenção que poderá ser ativado e desativado por administrador autorizado.

Comportamento esperado:
- visitantes e usuários comuns verão uma página ou aviso de manutenção;
- a mensagem pública poderá ser configurada;
- o acesso administrativo permanecerá disponível;
- dados dos usuários e notícias não serão apagados pela ativação;
- tarefas internas essenciais poderão continuar ou ser pausadas conforme configuração operacional;
- a ativação e a desativação serão registradas na auditoria;
- deverá ser possível realizar manutenção programada ou emergencial.

A manutenção deverá ser aplicada no backend, não apenas por ocultação de páginas no frontend. Rotas administrativas e verificações de saúde necessárias à operação deverão seguir regras próprias de acesso.

## 10.6. Auditoria administrativa

Toda ação administrativa relevante deverá gerar um registro contendo, quando aplicável:
- administrador responsável;
- tipo de ação;
- recurso afetado e identificador;
- data e hora em UTC;
- resultado da operação;
- valores anteriores e posteriores, quando seguro e pertinente;
- justificativa informada pelo administrador, quando exigida;
- endereço IP e informações técnicas úteis para investigação.

A auditoria deverá abranger, no mínimo:
- bloqueio e desbloqueio de usuários;
- alterações de plano e limites;
- mudanças em provedores e fontes;
- alterações de configurações;
- ativação e desativação do modo de manutenção;
- ações sobre notícias;
- reprocessamento de notificações e entregas;
- criação, alteração e revogação de papéis e permissões.

Não registrar senhas, hashes de senha, tokens de sessão, chaves de API ou outros segredos. Os registros deverão ter acesso restrito, proteção contra adulteração e política de retenção definida antes da produção.

## 10.7. Requisitos funcionais

| ID | Requisito |
|---|---|
| RF-024 | O sistema deverá disponibilizar painel administrativo protegido por autenticação e autorização. |
| RF-025 | O painel deverá apresentar indicadores gerais da plataforma. |
| RF-026 | Administradores autorizados deverão listar, pesquisar e consultar usuários. |
| RF-027 | Administradores autorizados deverão bloquear e desbloquear contas. |
| RF-028 | Administradores autorizados deverão consultar e alterar planos de usuários. |
| RF-029 | O painel deverá permitir consultar notícias armazenadas e seus metadados. |
| RF-030 | O painel deverá apresentar provedores, fontes e situação operacional das integrações. |
| RF-031 | O painel deverá permitir administrar parâmetros operacionais não secretos dos provedores. |
| RF-032 | O painel deverá permitir consultar planos, limites e recursos configurados. |
| RF-033 | O painel deverá apresentar o estado das notificações e entregas de e-mail. |
| RF-034 | O painel deverá apresentar relatórios e indicadores administrativos. |
| RF-035 | O sistema deverá permitir consultar registros de auditoria por filtros. |
| RF-036 | Administradores autorizados deverão alterar configurações gerais não secretas. |
| RF-037 | Administradores autorizados deverão ativar e desativar o modo de manutenção. |
| RF-038 | Durante a manutenção, visitantes e usuários comuns deverão receber um aviso apropriado. |
| RF-039 | O acesso administrativo deverá permanecer disponível durante a manutenção, conforme as regras de segurança. |
| RF-040 | O sistema deverá registrar as ações administrativas relevantes em auditoria. |

## 10.8. Requisitos não funcionais

| ID | Requisito |
|---|---|
| RNF-015 | Todas as operações administrativas deverão ser autorizadas no backend. |
| RNF-016 | O sistema deverá aplicar o princípio do menor privilégio aos papéis administrativos. |
| RNF-017 | Credenciais, senhas, tokens e chaves não poderão ser exibidos ou registrados em logs. |
| RNF-018 | Ações administrativas críticas deverão exigir confirmação e, quando definido, justificativa. |
| RNF-019 | Os registros de auditoria deverão ser protegidos contra alteração e acesso não autorizado. |
| RNF-020 | O modo de manutenção não deverá apagar dados nem desabilitar indevidamente os mecanismos de administração. |
| RNF-021 | Operações administrativas deverão validar dados e limites no servidor. |
| RNF-022 | Listagens administrativas deverão oferecer paginação e filtros para evitar consultas excessivas. |
| RNF-023 | A interface administrativa deverá apresentar feedback claro de sucesso, falha e operação em andamento. |

## 10.9. Impactos na arquitetura e no modelo de dados

O backend deverá organizar as responsabilidades administrativas em módulos ou pacotes coerentes com o monólito modular:

- `admin`: casos de uso e endpoints administrativos;
- `audit`: gravação e consulta dos registros de auditoria;
- `settings`: configurações gerais;
- `plans`: planos, recursos, limites e associação com contas;
- `users`: gestão de contas e papéis;
- `collection` e `integration`: operação dos provedores e coletas.

Entidades ou estruturas a avaliar na modelagem:
- `admin_roles`;
- `admin_permissions`;
- `admin_role_permissions`;
- `admin_audit_logs`;
- `system_settings`;
- `maintenance_settings`;
- `plans`;
- `plan_features`;
- `user_subscriptions`.

Essas estruturas deverão ser integradas às entidades existentes de usuários e papéis, evitando duplicação de conceitos. A modelagem física será detalhada antes das migrações Flyway.

## 10.10. Critérios de aceitação

- Usuário comum não consegue acessar endpoints administrativos.
- Administradores só executam ações permitidas pelo próprio papel.
- Bloqueios, desbloqueios e alterações de plano são validados no backend e auditados.
- O modo de manutenção apresenta aviso aos visitantes e preserva o acesso administrativo autorizado.
- A ativação da manutenção não apaga dados.
- Segredos e credenciais não aparecem em telas, respostas ou registros de auditoria.
- A consulta de auditoria permite identificar quem realizou cada ação administrativa relevante.
- Listagens e relatórios respeitam paginação, autorização e privacidade.

## 10.11. Pontos a definir na implementação

- Matriz detalhada de permissões por papel.
- Política de criação, convite e recuperação de acesso administrativo.
- Regras de confirmação e justificativa para cada ação crítica.
- Política de retenção e eventual arquivamento da auditoria.
- Quais tarefas de coleta continuam durante a manutenção.
- Quais indicadores e relatórios estarão disponíveis na primeira versão.
- Integração futura entre planos, assinaturas e gateway de pagamento.

## 10.12. Decisão registrada

Fica aprovado para o Radar de Notícias um painel administrativo com controle abrangente da plataforma, gerenciamento de usuários por administradores autorizados, modo de manutenção com aviso público e preservação do acesso administrativo, e auditoria de todas as ações administrativas relevantes.

A implementação deverá respeitar segregação de permissões, menor privilégio, validação no backend, proteção de segredos e privacidade dos usuários.
