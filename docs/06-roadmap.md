# 6. Plano de desenvolvimento

## Estratégia
O desenvolvimento será incremental. Cada etapa deverá produzir uma entrega verificável antes do início da seguinte. A sustentabilidade financeira será tratada em paralelo ao desenvolvimento, sem antecipar despesas comerciais.

## Etapas
### Etapa 01 — Planejamento e documentação
Entregas: visão geral, requisitos, regras de negócio, arquitetura, modelo conceitual, roadmap e estratégia financeira inicial, incluindo proposta dos planos Gratuito, Plus, Pro e Elite.
Critério: documentos revisados e decisões iniciais registradas.

### Etapa 02 — Preparação do ambiente
Entregas: estrutura do repositório, projetos Spring Boot e Next.js, PostgreSQL com Docker Compose, configurações, .gitignore e .env.example.
Critério: frontend, backend e banco iniciam localmente.

### Etapa 03 — Backend e persistência
Entregas: módulos, entidades, repositórios, migrações Flyway, serviços, controllers, tratamento de erros e testes.
Critério: API persiste e consulta dados de teste no PostgreSQL.

### Etapa 04 — Integração NewsData.io
Entregas: adaptador, API Key segura, consultas, mapeamento, paginação, deduplicação e logs.
Critério: notícias reais são obtidas e persistidas dentro dos limites da conta.

### Etapa 05 — Agregador
Entregas: página inicial, listagem paginada, pesquisa, filtros, link original e estados de carregamento, vazio e erro.
Critério: usuário encontra e abre notícias armazenadas.

### Etapa 06 — Monitoramento
Entregas: CRUD de monitoramentos, palavras-chave, avaliação de notícias, histórico e pausa/reativação.
Critério: notícias coletadas são relacionadas corretamente aos monitoramentos ativos sem duplicidade.

### Etapa 07 — Usuários e segurança
Entregas: cadastro, login, autorização, proteção de recursos privados, favoritos e testes de acesso indevido.
Critério: cada usuário acessa somente seus dados privados.

### Etapa 08 — Dashboard e administração
Entregas: indicadores por período, notícias por categoria e fonte, resumo dos monitoramentos, histórico de coleta e falhas.
Critério: indicadores correspondem aos dados persistidos.

### Etapa 09 — Qualidade e implantação
Entregas: testes, revisão de segurança, otimização, OpenAPI, Docker de produção, HTTPS, backup, deploy e verificação.
Critério: aplicação implantada, documentada e testada.

### Etapa 10 — Validação financeira e lançamento gradual
Entregas: levantamento de custos fixos e variáveis, métricas de uso, orçamento mensal, pesquisa de interesse nos planos, validação dos limites Gratuito/Plus/Pro/Elite, política comercial e análise dos termos dos provedores.
Critério: decisão documentada sobre lançar ou não os planos pagos, com preços e limites sustentados por dados reais. A camada pública gratuita deve continuar funcional.

## Ordem sugerida de implementação
1. Definir versões e criar esqueleto dos projetos.
2. Criar PostgreSQL com Docker Compose.
3. Configurar Flyway.
4. Implementar modelo e consulta de notícias.
5. Criar abstração do provedor.
6. Integrar NewsData.io.
7. Implementar deduplicação.
8. Criar endpoints de listagem e pesquisa.
9. Construir interface do agregador.
10. Implementar usuários e autenticação.
11. Implementar favoritos.
12. Implementar monitoramentos e palavras-chave.
13. Relacionar notícias aos monitoramentos.
14. Criar agendamento e histórico de coletas.
15. Criar dashboard.
16. Modelar e implementar limites e permissões dos planos, com configuração centralizada.
17. Finalizar testes e implantação.
18. Medir custos, validar interesse e só então decidir o lançamento comercial.

## Definição de pronto
- Atende ao requisito associado.
- Possui validações e tratamento de erros.
- Possui testes compatíveis com a complexidade.
- Está integrado à arquitetura.
- Documenta contratos e configurações alterados.
- Não introduz credenciais ou dados sensíveis no repositório.

## Riscos e mitigação
| Risco | Mitigação |
|---|---|
| Limite de créditos | Cache, coleta centralizada e orçamento de consultas |
| Mudança na API | Adaptador isolado e testes de contrato |
| Duplicidade | Identificadores externos e restrições únicas |
| Dados incompletos | Campos opcionais e validação |
| Indisponibilidade externa | Persistência local e tratamento de falhas |
| Crescimento de escopo | Entregas incrementais e priorização |
| Custos acima da receita | Medir custo por usuário, limitar consumo e adiar monetização até validar a margem |
| Consumo excessivo em planos superiores | Cotas por plano, limites configuráveis, coleta compartilhada e monitoramento de custos |

## Evoluções futuras
Outros provedores, notificações, exportação, regras avançadas, busca aprimorada, relatórios e recursos analíticos poderão ser avaliados após a versão inicial.
