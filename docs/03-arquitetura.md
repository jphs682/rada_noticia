# 3. Arquitetura

## Estilo arquitetural
O Radar de Notícias utilizará arquitetura cliente-servidor. O backend será um monólito modular e o frontend será um projeto separado. Essa opção reduz a complexidade operacional inicial e mantém responsabilidades bem definidas.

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
       -> collection / scheduler
       -> dashboard / administration
       -> PostgreSQL
       -> NewsProvider adapter
              -> NewsData.io
```

## Módulos do backend
- users: cadastro, perfil, autenticação e autorização.
- news: consulta, filtros, paginação, normalização e persistência.
- sources: identificação das fontes de publicação.
- monitoring: monitoramentos, palavras-chave e resultados.
- favorites: notícias favoritas por usuário.
- collection: agendamento, execução, limites e logs de coleta.
- dashboard: indicadores derivados dos dados persistidos.

## Organização sugerida
```text
backend/src/main/java/.../
  config/
  common/
  users/
  news/
  sources/
  monitoring/
  favorites/
  collection/
  dashboard/

frontend/
  app/
  components/
  features/
  lib/
  services/
  types/
  public/
```

## Fluxo de coleta
1. Agendador identifica tarefas pendentes.
2. Serviço verifica parâmetros e limites.
3. Adaptador consulta o provedor.
4. Resposta é validada e convertida para o modelo interno.
5. Notícias são deduplicadas e persistidas.
6. Monitoramentos ativos são avaliados.
7. Associações sem duplicidade são gravadas.
8. Execução é registrada.

## Integração resiliente
A integração externa ficará atrás de uma interface interna NewsProvider, com implementação inicial NewsDataProvider. Serão configurados timeout, tratamento de erros, tentativas limitadas e logs. Falhas não devem remover dados locais.

## Segurança
- Segredos em variáveis de ambiente ou mecanismo seguro.
- Arquivo .env fora do controle de versão.
- Senhas armazenadas com hash apropriado.
- Autorização por usuário e papel.
- Validação no servidor e CORS restrito.
- HTTPS em produção.
- Logs sem senhas, tokens ou API Keys.

## Ambientes
- Desenvolvimento: Docker Compose e configurações locais.
- Teste: serviços e banco isolados para automação.
- Produção: segredos próprios, HTTPS, backups e logs monitorados.

## API própria
A API REST será documentada com OpenAPI/Swagger. Endpoints e contratos definitivos serão especificados durante a implementação.