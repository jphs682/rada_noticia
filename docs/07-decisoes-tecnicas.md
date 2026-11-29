# 7. Decisões técnicas e premissas

Este documento registra decisões iniciais. Elas poderão ser revistas quando surgirem evidências técnicas ou novas necessidades. As escolhas de produto aprovadas estão detalhadas em [Decisões de produto e notificações](08-decisoes-produto-e-notificacoes.md).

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
Decisão: criar interface interna para provedores. Motivo: reduzir acoplamento com uma API externa específica. Apenas a NewsData.io será integrada na primeira versão; novos provedores ficam para etapas futuras.

## DEC-007 — Coleta centralizada
Decisão: executar consultas no backend por tarefas programadas e solicitações controladas. Motivo: evitar consumo de créditos a cada acesso do frontend.

## DEC-008 — Persistência local
Decisão: consultar dados armazenados após a coleta. Motivo: melhorar desempenho, preservar histórico e manter disponibilidade em falhas externas.

## DEC-009 — Migrações versionadas
Decisão: utilizar Flyway para alterações do banco. Motivo: tornar a evolução reproduzível e rastreável.

## DEC-010 — Segurança desde o início
Decisão: proteger credenciais, validar entradas, autorizar por recurso e testar acesso indevido. Motivo: incorporar segurança ao ciclo de desenvolvimento.

## DEC-011 — Acesso individual multiusuário
Decisão: permitir que qualquer pessoa crie uma conta individual. Cada conta terá seus próprios monitoramentos, favoritos e preferências. O backend será responsável por aplicar isolamento e autorização em cada operação. A política de quais notícias serão públicas e quais áreas exigirão login será detalhada nos requisitos de produto.

## DEC-012 — Alertas internos e por e-mail
Decisão: oferecer notificações internas e alertas por e-mail. O usuário poderá configurar os canais. A criação da notificação interna será independente da entrega de e-mail, com registro de tentativas e falhas no envio.

## DEC-013 — Preparação para múltiplos provedores
Decisão: integrar inicialmente apenas NewsData.io, mantendo um contrato interno comum para provedores. Novas integrações serão adicionadas em fases posteriores, sem exigir alteração das regras centrais de notícias e monitoramento.

## DEC-014 — Notificações idempotentes
Decisão: impedir notificações repetidas para a mesma combinação de usuário, notícia e monitoramento. As entregas por canal também deverão evitar duplicidade em reprocessamentos.

## DEC-015 — Modelo financeiro híbrido com prioridade de crescimento
Decisão: preservar consulta pública gratuita e avaliar recursos avançados em planos pagos. O objetivo financeiro é cobrir a operação e reinvestir em melhorias e expansão. Apoio voluntário e parcerias poderão apoiar as fases iniciais. A cobrança será gradual e dependerá da validação de demanda, custos reais e permissões contratuais dos provedores.

## DEC-016 — Estrutura de quatro níveis de planos
Decisão: adotar como estrutura comercial planejada os níveis Gratuito, Plus, Pro e Elite. Os preços mensais de referência são, respectivamente, R$ 0, R$ 14,90, R$ 24,90 e R$ 34,90. Os limites iniciais propostos são 3, 15, 40 e 100 monitoramentos; 5, 10, 15 e 20 palavras-chave por monitor; e cotas mensais de e-mail de 0, 30, 150 e 500. O Pro será apresentado como principal opção de custo-benefício, sem alegar popularidade antes de haver dados reais. Esses valores e limites foram aprovados para planejamento, mas só poderão ser lançados após validação de custos, demanda, capacidade técnica e permissões de uso dos dados. As notícias públicas básicas continuarão gratuitas.

## Pendências para validar
- Versões exatas de Java, Spring Boot, Node.js e Next.js.
- Estratégia de autenticação entre frontend e backend.
- Frequência de coleta compatível com o plano NewsData.io.
- Campos e filtros disponíveis na conta.
- Provedor de e-mail, domínio remetente e política de retentativas.
- Política de acesso público às notícias e áreas que exigem conta.
- Política de retenção e exclusão de notícias, contas e notificações.
- Hospedagem e estratégia de backup.
- Regras de consentimento, descadastro e preferências de e-mail.
- Licença do código.
- Custo real de servir cada plano e limites finais de consumo.
- Orçamento operacional e métricas que definirão o momento de monetizar.
