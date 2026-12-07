# 11. Contratos da API REST

## 11.1. Objetivo e escopo

Este documento define a proposta inicial de comunicação HTTP entre o frontend Next.js e o backend Spring Boot do Radar de Notícias. Os contratos são uma referência para implementação e documentação OpenAPI; nomes de campos e regras poderão ser refinados antes da primeira versão funcional, mantendo compatibilidade com os requisitos e decisões já aprovados.

A API será consumida pelo frontend. O frontend não acessará diretamente o PostgreSQL nem os provedores externos de notícias.

## 11.2. Convenções gerais

- Prefixo inicial: `/api/v1`.
- Protocolo: HTTPS em produção.
- Formato padrão: JSON em UTF-8.
- Datas e horários: ISO 8601 em UTC, por exemplo `2026-12-06T12:30:00Z`.
- Identificadores: UUID, salvo decisão técnica posterior em contrário.
- Nomes de propriedades: camelCase.
- Métodos HTTP e códigos de status seguirão a semântica convencional.
- Operações de listagem terão paginação e limites máximos de página.
- A API será descrita por OpenAPI e disponibilizada em interface Swagger somente nos ambientes autorizados.
- Versões incompatíveis serão publicadas sob novo prefixo; mudanças compatíveis poderão ser adicionadas à versão atual.

O prefixo poderá ser ajustado na configuração do projeto, mas deverá permanecer consistente entre backend, frontend, testes e documentação.

## 11.3. Autenticação e autorização

A estratégia exata de sessão/token ainda deverá ser definida no Documento 07 ou na etapa de implementação de segurança. Independentemente da tecnologia escolhida:

- endpoints públicos não exigem autenticação;
- endpoints de conta e recursos pessoais exigem usuário autenticado;
- endpoints administrativos exigem autenticação e permissão administrativa específica;
- a autorização será verificada no backend em toda requisição;
- IDs enviados pelo cliente nunca serão prova de propriedade;
- credenciais, tokens e chaves não serão retornados em respostas;
- senhas trafegarão somente por HTTPS e serão armazenadas exclusivamente como hash seguro.

### Papéis de referência

| Papel | Acesso |
|---|---|
| Visitante | Notícias públicas, pesquisa, filtros e planos públicos |
| Usuário | Recursos públicos e recursos próprios autenticados |
| Administrador de suporte | Operações de suporte explicitamente autorizadas |
| Administrador operacional | Operações de notícias, provedores, coletas e notificações autorizadas |
| Administrador principal | Administração completa, papéis e permissões |

Os papéis são referências de autorização. A implementação deverá usar permissões granulares, sem confiar apenas em verificações de interface.

## 11.4. Paginação, ordenação e filtros

Listagens utilizarão, preferencialmente, os parâmetros:

| Parâmetro | Tipo | Regra |
|---|---|---|
| `page` | inteiro | Índice iniciado em zero; padrão 0 |
| `size` | inteiro | Padrão 20; máximo inicial 100 |
| `sort` | texto | Campo permitido e direção, por exemplo `publishedAt,desc` |

O backend deverá validar campos de ordenação permitidos. Valores inválidos deverão gerar erro de validação, e não ser interpolados diretamente em consultas SQL.

Exemplo de consulta: `GET /api/v1/news?page=0&size=20&sort=publishedAt,desc`.

Formato de resposta paginada proposto:

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 0,
  "totalPages": 0,
  "first": true,
  "last": true
}
```

Filtros desconhecidos ou incompatíveis deverão ser rejeitados ou ignorados somente quando isso estiver documentado para o endpoint. A regra escolhida deverá ser consistente.

## 11.5. Formato de erros

Erros deverão seguir o formato Problem Details (RFC 9457), usando `application/problem+json`.

Exemplo:

```json
{
  "type": "https://radardenoticias.example/errors/validation",
  "title": "Dados inválidos",
  "status": 400,
  "detail": "Um ou mais campos precisam ser corrigidos.",
  "instance": "/api/v1/monitors",
  "code": "VALIDATION_ERROR",
  "fieldErrors": [
    {
      "field": "name",
      "message": "O nome é obrigatório."
    }
  ],
  "timestamp": "2026-12-06T12:30:00Z"
}
```

O domínio usado em `type` é ilustrativo e deverá ser substituído por endereço controlado pelo projeto. Respostas de erro não deverão expor stack traces, SQL, caminhos internos, segredos ou detalhes sensíveis.

Códigos usuais:

| HTTP | Uso |
|---|---|
| 200 | Consulta ou operação concluída |
| 201 | Recurso criado |
| 202 | Operação aceita para processamento assíncrono |
| 204 | Operação concluída sem corpo de resposta |
| 400 | Parâmetros ou corpo inválidos |
| 401 | Ausência de autenticação válida |
| 403 | Usuário autenticado sem permissão |
| 404 | Recurso inexistente ou não acessível conforme política de privacidade |
| 409 | Conflito de estado ou duplicidade |
| 413 | Corpo maior que o limite permitido |
| 415 | Tipo de conteúdo não suportado |
| 422 | Regra de negócio não atendida, quando adotado separadamente de 400 |
| 429 | Limite de requisições excedido |
| 500 | Erro interno inesperado |
| 503 | Serviço temporariamente indisponível ou manutenção |

## 11.6. Contratos públicos

### Notícias

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| GET | `/api/v1/news` | Listar notícias públicas com paginação e filtros | Público |
| GET | `/api/v1/news/{newsId}` | Consultar uma notícia pública | Público |
| GET | `/api/v1/news/search` | Pesquisar notícias por texto | Público |
| GET | `/api/v1/news/categories` | Listar categorias disponíveis | Público |
| GET | `/api/v1/news/sources` | Listar fontes públicas disponíveis | Público |

Filtros iniciais de `GET /news`:
- `q`: texto de pesquisa, quando informado;
- `category`: identificador ou slug da categoria;
- `source`: identificador da fonte;
- `country`: código de país disponível;
- `language`: código de idioma disponível;
- `from` e `to`: intervalo de publicação em ISO 8601;
- `page`, `size` e `sort`: paginação e ordenação.

Resposta pública resumida de notícia:

```json
{
  "id": "uuid",
  "title": "Título da notícia",
  "description": "Resumo ou descrição permitida",
  "url": "https://fonte.example/noticia",
  "imageUrl": null,
  "source": {
    "id": "uuid",
    "name": "Nome da fonte",
    "domain": "fonte.example"
  },
  "category": {
    "id": "uuid",
    "name": "Tecnologia",
    "slug": "tecnologia"
  },
  "language": "pt",
  "country": "br",
  "publishedAt": "2026-12-06T10:00:00Z",
  "collectedAt": "2026-12-06T10:15:00Z"
}
```

Os campos são ilustrativos e poderão ser nulos quando não fornecidos. A API retornará somente metadados e trechos cujo uso seja permitido pelos termos do provedor e pelos direitos aplicáveis. A URL original e a atribuição da fonte deverão ser preservadas. Não será prometida a disponibilização do texto integral.

## 11.7. Conta e autenticação

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| POST | `/api/v1/auth/register` | Criar conta | Público |
| POST | `/api/v1/auth/login` | Iniciar sessão | Público |
| POST | `/api/v1/auth/logout` | Encerrar sessão | Autenticado |
| POST | `/api/v1/auth/refresh` | Renovar credencial/sessão, se a estratégia adotada exigir | Conforme estratégia |
| POST | `/api/v1/auth/forgot-password` | Solicitar recuperação de senha | Público |
| POST | `/api/v1/auth/reset-password` | Redefinir senha com token temporário | Público com token válido |
| POST | `/api/v1/auth/verify-email` | Confirmar e-mail, caso essa política seja adotada | Público com token válido |
| GET | `/api/v1/users/me` | Consultar perfil da conta autenticada | Usuário |
| PATCH | `/api/v1/users/me` | Atualizar dados permitidos do próprio perfil | Usuário |
| PATCH | `/api/v1/users/me/password` | Alterar a própria senha | Usuário |
| DELETE | `/api/v1/users/me` | Solicitar exclusão da própria conta | Usuário |

Corpo proposto para cadastro:

```json
{
  "name": "Nome do usuário",
  "email": "usuario@example.com",
  "password": "senha informada pelo usuário"
}
```

Regras:
- e-mail deverá ser normalizado e único;
- senha deverá atender à política de segurança definida na implementação;
- respostas de recuperação não deverão revelar se um e-mail está cadastrado;
- tokens de recuperação e confirmação deverão ter validade, uso único e armazenamento seguro;
- exclusão de conta deverá respeitar obrigações legais, retenção necessária e política de privacidade;
- a política de confirmação de e-mail permanece pendente de decisão.

O contrato de login não fixa neste documento se a resposta usará cookie seguro ou token no corpo. Essa decisão deverá considerar proteção contra CSRF, XSS, armazenamento no navegador, CORS e arquitetura de implantação.

## 11.8. Monitoramentos

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| GET | `/api/v1/monitors` | Listar monitoramentos do usuário | Usuário |
| POST | `/api/v1/monitors` | Criar monitoramento | Usuário |
| GET | `/api/v1/monitors/{monitorId}` | Consultar monitoramento próprio | Proprietário |
| PATCH | `/api/v1/monitors/{monitorId}` | Alterar nome ou estado permitido | Proprietário |
| DELETE | `/api/v1/monitors/{monitorId}` | Excluir monitoramento próprio | Proprietário |
| POST | `/api/v1/monitors/{monitorId}/keywords` | Adicionar palavra-chave | Proprietário |
| DELETE | `/api/v1/monitors/{monitorId}/keywords/{keywordId}` | Remover palavra-chave | Proprietário |
| GET | `/api/v1/monitors/{monitorId}/results` | Consultar resultados do monitoramento | Proprietário |

Corpo de criação:

```json
{
  "name": "Acompanhar energia solar",
  "keywords": ["energia solar", "painéis solares"],
  "status": "ACTIVE"
}
```

Regras:
- o proprietário será obtido da identidade autenticada, nunca de um `userId` confiado no corpo;
- quantidade de monitoramentos e palavras-chave deverá respeitar o plano vigente;
- estados permitidos inicialmente: `ACTIVE` e `PAUSED`;
- palavras-chave serão normalizadas para comparação e deduplicação;
- resultados deverão ser acessíveis somente ao proprietário do monitoramento;
- exclusão deverá tratar associações e histórico conforme política de retenção, sem apagar notícias globais compartilhadas.

## 11.9. Favoritos

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| GET | `/api/v1/favorites` | Listar favoritos do usuário | Usuário |
| PUT | `/api/v1/favorites/{newsId}` | Adicionar notícia aos favoritos | Usuário |
| DELETE | `/api/v1/favorites/{newsId}` | Remover notícia dos favoritos | Usuário |

O uso de PUT torna a operação de adicionar favorito idempotente. A mesma notícia não poderá aparecer duplicada na lista de favoritos de uma conta.

## 11.10. Notificações e preferências

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| GET | `/api/v1/notifications` | Listar notificações próprias | Usuário |
| GET | `/api/v1/notifications/unread-count` | Consultar quantidade não lida | Usuário |
| PATCH | `/api/v1/notifications/{notificationId}/read` | Marcar notificação como lida | Proprietário |
| PATCH | `/api/v1/notifications/read-all` | Marcar todas as próprias notificações como lidas | Usuário |
| GET | `/api/v1/users/me/notification-preferences` | Consultar preferências | Usuário |
| PUT | `/api/v1/users/me/notification-preferences` | Atualizar preferências | Usuário |

Corpo de preferências:

```json
{
  "internalEnabled": true,
  "emailEnabled": false
}
```

A notificação interna e a entrega por e-mail serão processos independentes. Falha de e-mail não removerá a notificação interna. Listagens e alterações serão sempre limitadas ao usuário autenticado.

## 11.11. Planos públicos e assinatura

| Método | Rota | Descrição | Acesso |
|---|---|---|---|
| GET | `/api/v1/plans` | Listar planos e recursos públicos | Público |
| GET | `/api/v1/users/me/plan` | Consultar plano e limites efetivos da conta | Usuário |

A API pública poderá apresentar Gratuito, Plus, Pro e Elite, com preços de referência e recursos habilitados. Enquanto não houver gateway e política comercial implementados, esses valores serão informativos e não permitirão contratação ou cobrança.

Endpoints de pagamento, checkout, cancelamento de assinatura e webhooks não fazem parte desta primeira definição. Serão especificados após escolha do provedor de pagamento e validação comercial.

## 11.12. Administração

Todos os endpoints desta seção exigem autenticação administrativa e permissão específica. O identificador do administrador será obtido da sessão autenticada. Ações administrativas relevantes deverão gerar auditoria.

### Visão geral e usuários

| Método | Rota | Descrição | Permissão sugerida |
|---|---|---|---|
| GET | `/api/v1/admin/dashboard` | Indicadores gerais | `DASHBOARD_READ` |
| GET | `/api/v1/admin/users` | Listar e filtrar usuários | `USERS_READ` |
| GET | `/api/v1/admin/users/{userId}` | Consultar usuário | `USERS_READ` |
| PATCH | `/api/v1/admin/users/{userId}/status` | Bloquear/desbloquear usuário | `USERS_MANAGE` |
| PATCH | `/api/v1/admin/users/{userId}/plan` | Alterar plano do usuário | `PLANS_ASSIGN` |

Filtros administrativos de usuários poderão incluir e-mail, nome, estado, plano e intervalo de cadastro. A resposta nunca incluirá senha, hash, token ou segredo.

Exemplo de alteração de estado:

```json
{
  "status": "BLOCKED",
  "reason": "Justificativa administrativa"
}
```

Exemplo de atribuição de plano:

```json
{
  "planId": "uuid",
  "reason": "Ajuste solicitado pelo suporte"
}
```

### Notícias, fontes e coletas

| Método | Rota | Descrição | Permissão sugerida |
|---|---|---|---|
| GET | `/api/v1/admin/news` | Consultar notícias e metadados | `NEWS_READ` |
| GET | `/api/v1/admin/news/{newsId}` | Consultar registro de notícia | `NEWS_READ` |
| PATCH | `/api/v1/admin/news/{newsId}/visibility` | Alterar visibilidade administrativa, se aplicável | `NEWS_MANAGE` |
| GET | `/api/v1/admin/providers` | Listar provedores | `PROVIDERS_READ` |
| GET | `/api/v1/admin/providers/{providerId}` | Consultar provedor e estado operacional | `PROVIDERS_READ` |
| PATCH | `/api/v1/admin/providers/{providerId}/status` | Habilitar/desabilitar provedor | `PROVIDERS_MANAGE` |
| GET | `/api/v1/admin/collections` | Listar execuções de coleta | `COLLECTIONS_READ` |
| GET | `/api/v1/admin/collections/{collectionId}` | Consultar execução e resultado | `COLLECTIONS_READ` |
| POST | `/api/v1/admin/collections` | Solicitar coleta manual controlada | `COLLECTIONS_RUN` |

A solicitação de coleta poderá responder HTTP 202 com identificador da execução. O backend deverá aplicar limites, impedir concorrência indevida e registrar o solicitante. Chaves e credenciais dos provedores nunca serão retornadas.

### Planos, notificações e relatórios

| Método | Rota | Descrição | Permissão sugerida |
|---|---|---|---|
| GET | `/api/v1/admin/plans` | Listar planos e configurações | `PLANS_READ` |
| GET | `/api/v1/admin/plans/{planId}` | Consultar plano | `PLANS_READ` |
| POST | `/api/v1/admin/plans` | Criar plano | `PLANS_MANAGE` |
| PATCH | `/api/v1/admin/plans/{planId}` | Alterar plano e limites | `PLANS_MANAGE` |
| GET | `/api/v1/admin/notifications/deliveries` | Consultar entregas e falhas | `NOTIFICATIONS_READ` |
| POST | `/api/v1/admin/notifications/deliveries/{deliveryId}/retry` | Solicitar nova tentativa controlada | `NOTIFICATIONS_RETRY` |
| GET | `/api/v1/admin/reports/usage` | Indicadores agregados de utilização | `REPORTS_READ` |
| GET | `/api/v1/admin/reports/collections` | Indicadores de coleta | `REPORTS_READ` |

Alterações de plano deverão validar limites, referências e integridade. A criação ou reprocessamento de entrega deverá ser idempotente e respeitar cotas e regras anti-duplicidade.

### Auditoria, configurações e manutenção

| Método | Rota | Descrição | Permissão sugerida |
|---|---|---|---|
| GET | `/api/v1/admin/audit-logs` | Consultar auditoria com filtros | `AUDIT_READ` |
| GET | `/api/v1/admin/settings` | Consultar configurações não secretas | `SETTINGS_READ` |
| PATCH | `/api/v1/admin/settings` | Alterar configurações não secretas | `SETTINGS_MANAGE` |
| GET | `/api/v1/admin/maintenance` | Consultar estado de manutenção | `MAINTENANCE_READ` |
| PUT | `/api/v1/admin/maintenance` | Ativar/desativar manutenção e configurar aviso | `MAINTENANCE_MANAGE` |
| GET | `/api/v1/admin/roles` | Listar papéis e permissões | `ROLES_READ` |
| PUT | `/api/v1/admin/users/{userId}/roles` | Atribuir papéis administrativos | `ROLES_MANAGE` |

Exemplo de configuração de manutenção:

```json
{
  "enabled": true,
  "publicMessage": "Estamos realizando uma manutenção. Voltaremos em breve.",
  "scheduledEndAt": "2026-12-06T15:00:00Z"
}
```

O acesso administrativo deverá permanecer disponível durante a manutenção. A ativação não poderá apagar dados. A configuração de papéis deverá impedir a remoção acidental do último administrador principal ativo.

## 11.13. Regras transversais de segurança

1. **Propriedade:** consultas e alterações de monitores, favoritos e notificações sempre verificam o proprietário no servidor.
2. **Menor privilégio:** cada rota administrativa exige permissão explícita; não basta ocultar o botão no frontend.
3. **Mass assignment:** DTOs de entrada aceitarão somente campos editáveis para a operação; nunca aceitarão campos internos como `role`, `ownerId`, `passwordHash` ou flags privilegiadas sem fluxo específico.
4. **Validação:** validar formato, tamanho, limites, estados e transições de negócio no backend.
5. **Rate limiting:** aplicar limites especialmente em login, cadastro, recuperação de senha, pesquisa e operações administrativas sensíveis.
6. **CORS e CSRF:** configurar origens confiáveis e proteção CSRF conforme o mecanismo de autenticação escolhido.
7. **Auditoria:** registrar ator, ação, recurso, data/hora, resultado e justificativa quando exigida; nunca registrar senhas, tokens ou chaves.
8. **Privacidade:** evitar revelar a existência de contas em fluxos de autenticação e recuperação; respostas de recursos privados devem seguir política consistente contra enumeração.
9. **Transporte:** HTTPS obrigatório em produção.
10. **Segredos:** chaves de provedores e credenciais serão configuradas no ambiente seguro do backend, fora das respostas HTTP e do controle de versão.

## 11.14. Idempotência, concorrência e consistência

- PUT e DELETE deverão ter comportamento idempotente sempre que possível.
- Operações que possam ser repetidas por falha de rede — por exemplo, solicitação de coleta, reprocessamento de entrega ou ações financeiras futuras — deverão avaliar chave de idempotência e registro de operação.
- Restrições únicas no banco protegerão favoritos, palavras-chave associadas, resultados e entregas contra duplicidade.
- Alterações concorrentes de configurações administrativas poderão utilizar controle otimista de versão.
- Operações assíncronas retornarão identificador para consulta posterior quando necessário.
- O backend não deverá manter uma requisição HTTP aberta aguardando coletas longas ou envio de grandes lotes de e-mail.

## 11.15. Documentação e testes da API

A implementação deverá:
- gerar especificação OpenAPI a partir dos contratos implementados;
- manter exemplos de requisição e resposta;
- documentar autenticação, permissões, parâmetros, erros e limites;
- testar respostas de sucesso e falha;
- testar acesso anônimo a rotas protegidas;
- testar usuário tentando acessar recurso de outro usuário;
- testar usuário comum tentando acessar rotas administrativas;
- testar cada permissão administrativa;
- testar paginação, filtros, validação e limites;
- testar idempotência e prevenção de duplicidades;
- testar modo de manutenção sem bloquear rotas administrativas essenciais.

A especificação OpenAPI deverá refletir o comportamento real da aplicação. Este documento, isoladamente, não significa que os endpoints já estejam implementados.

## 11.16. Sequência sugerida de implementação

1. Configurar prefixo da API, tratamento global de erros, validação e OpenAPI.
2. Implementar cadastro, autenticação, perfil e autorização.
3. Implementar consulta pública de notícias e paginação.
4. Implementar monitoramentos, palavras-chave e resultados.
5. Implementar favoritos.
6. Implementar notificações e preferências.
7. Implementar planos e aplicação dos limites no backend.
8. Implementar módulos administrativos e permissões.
9. Implementar auditoria, configurações e modo de manutenção.
10. Completar testes de integração, segurança e documentação.

A autenticação e autorização deverão estar funcionando antes da liberação de recursos privados e administrativos.

## 11.17. Decisões pendentes

- Escolher autenticação baseada em sessão/cookie ou tokens e documentar rotação, expiração, CSRF e logout.
- Decidir se o cadastro exigirá confirmação de e-mail.
- Definir política de exclusão e anonimização de conta.
- Definir filtros e campos públicos finais conforme dados disponíveis e permissões dos provedores.
- Definir matriz completa de permissões administrativas.
- Escolher serviço de e-mail e mecanismo de entrega.
- Escolher provedor de pagamento antes de desenhar endpoints de cobrança.
- Definir limites de requisições por rota e perfil.
- Definir política de retenção de logs e auditoria.

## 11.18. Decisão registrada

Fica estabelecido como proposta inicial o prefixo `/api/v1`, comunicação HTTP/JSON, paginação padronizada, erros no formato Problem Details, documentação OpenAPI e separação entre endpoints públicos, autenticados e administrativos.

Os contratos deste documento orientarão a implementação do backend Spring Boot e a integração do frontend Next.js. Decisões ainda abertas deverão ser resolvidas antes de implementar os fluxos correspondentes, sem comprometer os princípios de segurança, privacidade, isolamento de dados e controle de custos do Radar de Notícias.
