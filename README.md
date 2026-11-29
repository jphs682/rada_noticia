# Radar de Notícias

Aplicação web para agregação e monitoramento de notícias. O sistema reúne publicações de diferentes fontes e permite acompanhar assuntos por palavras-chave.

> Situação: planejamento e documentação. As tecnologias e funcionalidades são propostas iniciais e serão validadas durante a implementação.

## Objetivos
- Reunir notícias de diferentes fontes em uma interface.
- Pesquisar e filtrar publicações por assunto e metadados disponíveis.
- Permitir que usuários criem monitoramentos por palavras-chave.
- Relacionar notícias coletadas aos monitoramentos.
- Oferecer favoritos, histórico e indicadores.

## Stack proposta
| Camada | Tecnologia |
|---|---|
| Frontend | Next.js, React e TypeScript |
| Estilização | Tailwind CSS |
| Backend | Java e Spring Boot |
| Banco de dados | PostgreSQL |
| Persistência | Spring Data JPA / Hibernate |
| Migrações | Flyway |
| Segurança | Spring Security |
| Testes | JUnit 5 e Mockito |
| Ambiente local | Docker Compose |
| Provedor inicial | NewsData.io |

Arquitetura inicial: monólito modular no backend, com frontend separado. Microsserviços não fazem parte do escopo inicial.

## Documentação
- [Visão geral e escopo](docs/01-visao-geral.md)
- [Requisitos e regras de negócio](docs/02-requisitos.md)
- [Arquitetura](docs/03-arquitetura.md)
- [Modelo de dados](docs/04-modelagem-de-dados.md)
- [Integração NewsData.io](docs/05-integracao-newsdata.md)
- [Roadmap](docs/06-roadmap.md)
- [Decisões técnicas](docs/07-decisoes-tecnicas.md)

## Princípios
1. Proteger credenciais e dados dos usuários.
2. Isolar provedores externos das regras de negócio.
3. Evitar consultas externas desnecessárias com persistência e cache.
4. Respeitar limites, termos de uso e direitos das fontes.
5. Desenvolver em etapas testáveis e documentadas.

## Situação atual
Etapa 01 — Planejamento e documentação. A implementação começará após a revisão dos requisitos, arquitetura e modelo de dados.

## Licença
A licença do código ainda será definida antes de uma distribuição pública.