<!-- BANNER:START -->
<p align="center">
  <img src="assets/radar-cybertech-banner.svg" alt="Radar de Notícias — Informação em movimento" width="100%">
</p>
<!-- BANNER:END -->

<h1 align="center">Radar de Notícias</h1>

<p align="center">
  <strong>Acompanhe assuntos. Conecte fontes. Descubra tendências.</strong><br>
  Uma proposta de plataforma para agregação e monitoramento inteligente de notícias.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-planejamento-0ea5e9?style=for-the-badge" alt="Status: planejamento">
  <img src="https://img.shields.io/badge/documentação-em%20desenvolvimento-8b5cf6?style=for-the-badge" alt="Documentação em desenvolvimento">
</p>

---

## Sobre o projeto

O **Radar de Notícias** é uma aplicação web em planejamento para reunir publicações de diferentes fontes e permitir que pessoas acompanhem temas de interesse por meio de palavras-chave e monitoramentos personalizados.

> **Situação:** planejamento e documentação. As tecnologias, limites e preços dos planos são propostas iniciais e serão validadas durante a implementação.

## Objetivos

- Reunir notícias de diferentes fontes em uma interface.
- Pesquisar e filtrar publicações por assunto e metadados disponíveis.
- Permitir que usuários criem monitoramentos por palavras-chave.
- Relacionar notícias coletadas aos monitoramentos.
- Oferecer favoritos, histórico, notificações e indicadores.

## Direção do produto

- **Acesso individual:** qualquer pessoa poderá criar uma conta.
- **Dados por usuário:** cada pessoa terá seus próprios monitoramentos, palavras-chave, favoritos e preferências.
- **Alertas:** notificações internas e e-mail, com preferências configuráveis.
- **Integração inicial:** NewsData.io, com arquitetura preparada para outros provedores.
- **Modelo financeiro híbrido:** notícias públicas gratuitas e quatro níveis de uso — Gratuito, Plus, Pro e Elite — com recursos e limites progressivos, sujeitos à validação de custos e demanda.

## Planos propostos

| Plano | Preço mensal de referência | Monitoramentos | Palavras-chave por monitor |
|---|---:|---:|---:|
| Gratuito | R$ 0 | 3 | 5 |
| Plus | R$ 14,90 | 15 | 10 |
| Pro | R$ 24,90 | 40 | 15 |
| Elite | R$ 34,90 | 100 | 20 |

Os planos pagos também terão cotas progressivas de e-mail, histórico e recursos avançados. **Preços e limites são hipóteses de planejamento, não uma oferta comercial vigente.** Consulte [sustentabilidade financeira](docs/09-sustentabilidade-financeira.md).

## Tecnologias previstas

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

A arquitetura inicial prevê um **monólito modular no backend**, com frontend separado. Microsserviços não fazem parte do escopo inicial.

## Documentação

A documentação do projeto está organizada por assunto:

- [Visão geral e escopo](docs/01-visao-geral.md)
- [Requisitos e regras de negócio](docs/02-requisitos.md)
- [Arquitetura](docs/03-arquitetura.md)
- [Modelo de dados](docs/04-modelagem-de-dados.md)
- [Integração NewsData.io](docs/05-integracao-newsdata.md)
- [Roadmap](docs/06-roadmap.md)
- [Decisões técnicas](docs/07-decisoes-tecnicas.md)
- [Decisões de produto e notificações](docs/08-decisoes-produto-e-notificacoes.md)
- [Sustentabilidade financeira e planos](docs/09-sustentabilidade-financeira.md)
- [Painel administrativo](docs/10-painel-administrativo.md)
- [Contratos da API REST](docs/11-contratos-api-rest.md)

## Princípios do projeto

1. Proteger credenciais e dados dos usuários.
2. Isolar provedores externos das regras de negócio.
3. Evitar consultas externas desnecessárias com persistência e cache.
4. Respeitar limites, termos de uso e direitos das fontes.
5. Desenvolver em etapas testáveis e documentadas.
6. Garantir isolamento dos dados privados entre contas.
7. Tratar notificações e e-mails como processos independentes da coleta de notícias.
8. Crescer de forma sustentável, medindo custos antes de assumir despesas ou lançar planos pagos.

## Situação atual

**Etapa 01 — Planejamento e documentação.** A implementação começará após a revisão dos requisitos, arquitetura e modelo de dados.

## Licença

A licença do código ainda será definida antes de uma distribuição pública.
