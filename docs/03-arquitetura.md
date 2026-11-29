# 3. Arquitetura

## Estilo arquitetural
O Radar de Notícias utilizará arquitetura cliente-servidor. O backend será um monólito modular e o frontend será um projeto separado. Essa opção reduz a complexidade operacional inicial e mantém responsabilidades bem definidas.

A aplicação será multiusuário: cada pessoa poderá criar uma conta e administrar seus próprios recursos. O backend será responsável por autenticação, autorização e isolamento dos dados.

## Tecnologias propostas
| Componente | Tecnologia |
|---|---|
| Frontend | Next.js, React e TypeScript |
| Estilização | Tailwind CSS |
| Backend | Java e Spring Boot |
| Banco | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| Migrações | Flyway |
| Segurança | Spring Security |
| Testes | JUnit 5 e Mockito |
| Ambiente | Docker Compose |

Versões exatas serão escolhidas na criação dos projetos, priorizando versões estáveis e compatíveis.

## Visão de componentes
```text
Navegador
  -> Frontend Next.js
  -> API REST Spring Boot
       -> users / security
       -> news / sources
       -> monitoring
       -> favorites
       -> notifications
       -> collection / scheduler
       -> dashboard / administration
       -> PostgreSQL
       -> NewsProvider
              -> NewsDataProvider
                     -> NewsData.io
              -> futuros adaptadores de provedores
       -> EmailSender
              -> serviço de e-mail configurado
```

## Módulos do backend
- users: cadastro, perfil, autenticação e autorização.
- news: consulta, filtros, paginação, normalização e persistência.
- sources: identificação das fontes de publicação.
- monitoring: monitoramentos, palavras-chave e resultados.
- favorites: notícias favoritas por usuário.
- notifications: notificações internas, preferências e controle de entregas.
- collection: agendamento, execução, limites e logs de coleta.
- integration: contratos e adaptadores para provedores externos e serviço de e-mail.
- dashboard: indicadores derivados dos dados persistidos.

## Comunicação entre frontend e backend
O frontend Next.js consumirá a API REST do Spring Boot por HTTP e JSON. O frontend não acessará diretamente o PostgreSQL nem a NewsData.io. A API será documentada com OpenAPI/Swagger. Os contratos e endpoints serão detalhados em documento próprio.

## Integração com provedores de notícias
O módulo de coleta dependerá de um contrato interno `NewsProvider`. A implementação inicial será `NewsDataProvider`, responsável por conversar com a NewsData.io e converter sua resposta para um modelo interno independente do fornecedor. Outros provedores poderão implementar o mesmo contrato futuramente.

## Fluxo de coleta
1. Agendador identifica tarefas pendentes.
2. Serviço verifica parâmetros e limites.
3. Adaptador consulta o provedor.
4. Resposta é validada e convertida para o modelo interno.
5. Notícias são deduplicadas e persistidas.
6. Monitoramentos ativos são avaliados.
7. Associações sem duplicidade são gravadas.
8. Notificações internas são criadas e entregas por e-mail são programadas conforme preferências.
9. Execução é registrada.

## Notificações e e-mail
A criação da notificação interna será independente da entrega de e-mail. O envio por e-mail deverá ocorrer por processo controlado, com registro de status e tentativas. Uma falha no provedor de e-mail não deverá interromper a coleta nem apagar notificações internas. Preferências de canal serão respeitadas.

## Integração resiliente
Integrações externas ficarão atrás de contratos internos. Serão configurados timeout, tratamento de erros, tentativas limitadas com espera progressiva e logs. Um circuit breaker poderá ser adotado para proteger o sistema de falhas prolongadas. Falhas não devem remover dados locais.

## Segurança
- Segredos em variáveis de ambiente ou mecanismo seguro.
- Arquivo .env fora do controle de versão.
- Senhas armazenadas com hash apropriado.
- Autorização por usuário e papel, aplicada no backend.
- Isolamento de recursos privados por proprietário.
- Validação no servidor e CORS restrito.
- HTTPS em produção.
- Logs sem senhas, tokens ou API Keys.
- Proteção contra enumeração de contas e abuso de cadastro será avaliada na implementação.

## Ambientes
- Desenvolvimento: Docker Compose e configurações locais.
- Teste: serviços e banco isolados para automação.
- Produção: segredos próprios, HTTPS, backups e logs monitorados.

## Pontos ainda a detalhar
- Estratégia de autenticação entre frontend e backend.
- Provedor de e-mail e política de retentativas.
- Frequência de coleta compatível com o plano NewsData.io.
- Política de acesso público às notícias e áreas que exigem conta.
- Política de retenção e exclusão de dados.
