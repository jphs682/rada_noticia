# 4. Modelagem conceitual de dados

Este é um modelo conceitual inicial. Tipos, restrições, índices e nomes definitivos serão refinados durante a implementação com PostgreSQL e Flyway.

## Entidades propostas
| Entidade | Responsabilidade | Campos principais |
|---|---|---|
| users | Contas | id, name, email, password_hash, status, created_at |
| roles | Papéis | id, name |
| user_roles | Papéis por usuário | user_id, role_id |
| sources | Fontes | id, provider, external_id, name, domain |
| categories | Categorias | id, name, slug |
| articles | Notícias | id, provider, external_id, source_id, category_id, title, description, url, image_url, language, country, published_at, collected_at |
| monitors | Monitoramentos | id, user_id, name, status, created_at |
| keywords | Palavras-chave | id, term, normalized_term |
| monitor_keywords | Termos por monitoramento | monitor_id, keyword_id |
| article_monitors | Resultados | article_id, monitor_id, matched_keyword_id, matched_at |
| favorites | Favoritos | user_id, article_id, created_at |
| notification_preferences | Preferências | user_id, internal_enabled, email_enabled, created_at, updated_at |
| notifications | Notificações internas | id, user_id, article_id, monitor_id, title, message, read_at, created_at |
| notification_deliveries | Entregas por canal | id, notification_id, channel, status, attempts, last_attempt_at, sent_at, error_message |
| collection_logs | Execuções | id, provider, started_at, finished_at, status, records_received, records_saved, error_message |

## Relacionamentos
- Um usuário possui vários monitoramentos e favoritos.
- Um usuário possui preferências de notificação.
- Um usuário recebe várias notificações.
- Uma notificação pode estar associada a uma notícia e a um monitoramento.
- Uma notificação pode ter entregas por canais diferentes, como e-mail.
- Uma fonte publica várias notícias.
- Uma categoria classifica várias notícias.
- Um monitoramento contém várias palavras-chave.
- Uma palavra-chave pode ser reutilizada em monitoramentos distintos.
- Uma notícia pode corresponder a vários monitoramentos.
- Uma execução de coleta processa várias notícias.

## Diagrama conceitual
```mermaid
erDiagram
  USERS ||--o{ MONITORS : owns
  USERS ||--o{ FAVORITES : creates
  USERS ||--o{ USER_ROLES : has
  ROLES ||--o{ USER_ROLES : assigned
  USERS ||--|| NOTIFICATION_PREFERENCES : configures
  USERS ||--o{ NOTIFICATIONS : receives
  NOTIFICATIONS ||--o{ NOTIFICATION_DELIVERIES : delivered_by
  ARTICLES ||--o{ NOTIFICATIONS : references
  MONITORS ||--o{ NOTIFICATIONS : triggers
  SOURCES ||--o{ ARTICLES : publishes
  CATEGORIES ||--o{ ARTICLES : classifies
  MONITORS ||--o{ MONITOR_KEYWORDS : contains
  KEYWORDS ||--o{ MONITOR_KEYWORDS : used_in
  ARTICLES ||--o{ ARTICLE_MONITORS : matches
  MONITORS ||--o{ ARTICLE_MONITORS : receives
  KEYWORDS ||--o{ ARTICLE_MONITORS : matched_by
  ARTICLES ||--o{ FAVORITES : saved_as
```

## Integridade e deduplicação
Restrições únicas deverão ser avaliadas para e-mail, identificador externo da notícia combinado ao provedor, associação monitoramento-palavra-chave, associação notícia-monitoramento, favorito usuário-notícia e notificação por usuário/notícia/monitoramento. URL normalizada será uma chave auxiliar quando não houver identificador externo confiável.

Entregas devem ser únicas por notificação e canal, para evitar disparos duplicados em reprocessamentos. O processamento de envio deverá ser idempotente sempre que possível.

## Dados externos
Armazenar somente campos necessários. Campos ausentes devem ser opcionais. O modelo interno não deve depender diretamente do JSON da NewsData.io. Dados adicionais em JSON só devem ser guardados quando houver justificativa.

## Datas
Armazenar datas de publicação e coleta separadamente, preferencialmente em UTC. A data de publicação não deve ser confundida com a data de coleta.

## Privacidade e retenção
Armazenar apenas dados pessoais necessários. Logs não devem conter credenciais. Políticas de retenção, exclusão e exportação deverão ser definidas antes da produção. Notificações e registros de entrega também terão política de retenção definida.
