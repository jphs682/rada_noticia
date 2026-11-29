# 7. Decisões técnicas e premissas

Este documento registra decisões iniciais. Elas poderão ser revistas quando surgirem evidências técnicas ou novas necessidades.

## DEC-001 — Monólito modular
Decisão: um backend Spring Boot organizado por módulos. Motivo: o escopo inicial não justifica a complexidade de microsserviços.

## DEC-002 — Frontend e backend separados
Decisão: Next.js e Spring Boot em diretórios próprios no mesmo repositório. Motivo: separar responsabilidades e permitir evolução independente.

## DEC-003 — Java e Spring Boot
Decisão: utilizar Java com Spring Boot. Motivo: ecossistema maduro para APIs, persistência, segurança e testes, além de aprofundar o estudo de Java.

## DEC-004 — PostgreSQL
Decisão: utilizar PostgreSQL. Motivo: integridade relacional, transações, índices e recursos adequados ao domínio.

## DEC-005 — NewsData.io como primeiro provedor
Decisão: iniciar pela NewsData.io. Motivo: validar agregação sem desenvolver coletores próprios para cada portal. Ressalva: limites, campos, direitos e frequência dependem do plano e dos termos vigentes.

## DEC-006 — Adaptador de provedores
Decisão: criar interface interna para provedores. Motivo: reduzir acoplamento com uma API externa específica.

## DEC-007 — Coleta centralizada
Decisão: executar consultas no backend por tarefas programadas e solicitações controladas. Motivo: evitar consumo de créditos a cada acesso do frontend.

## DEC-008 — Persistência local
Decisão: consultar dados armazenados após a coleta. Motivo: melhorar desempenho, preservar histórico e manter disponibilidade em falhas externas.

## DEC-009 — Migrações versionadas
Decisão: utilizar Flyway para alterações do banco. Motivo: tornar a evolução reproduzível e rastreável.

## DEC-010 — Segurança desde o início
Decisão: proteger credenciais, validar entradas, autorizar por recurso e testar acesso indevido. Motivo: incorporar segurança ao ciclo de desenvolvimento.

## Pendências para validar
- Versões exatas de Java, Spring Boot, Node.js e Next.js.
- Estratégia de autenticação entre frontend e backend.
- Frequência de coleta compatível com o plano NewsData.io.
- Campos e filtros disponíveis na conta.
- Política de retenção e exclusão de notícias.
- Licença do código.
- Hospedagem e estratégia de backup.