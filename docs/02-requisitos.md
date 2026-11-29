# 2. Requisitos do sistema

## Atores
| Ator | Responsabilidade |
|---|---|
| Visitante | Consulta, pesquisa e filtra notícias públicas sem criar conta. |
| Usuário | Cria e gerencia a própria conta, favoritos, monitoramentos e preferências de notificação. |
| Administrador | Gerencia recursos administrativos e operacionais, sem acesso irrestrito desnecessário a dados privados. |
| Provedor externo | Disponibiliza dados de notícias. |
| Agendador | Inicia coletas programadas e tarefas internas. |
| Serviço de e-mail | Transporta mensagens de notificação por e-mail. |

## Requisitos funcionais
| ID | Requisito | Prioridade |
|---|---|---|
| RF-001 | Consultar notícias por provedor externo. | Alta |
| RF-002 | Normalizar e armazenar notícias. | Alta |
| RF-003 | Evitar inserção de notícias duplicadas. | Alta |
| RF-004 | Listar notícias armazenadas em área pública. | Alta |
| RF-005 | Permitir pesquisa pública por texto. | Alta |
| RF-006 | Permitir filtros públicos por metadados disponíveis. | Média |
| RF-007 | Exibir fonte e link original. | Alta |
| RF-008 | Paginar resultados públicos. | Alta |
| RF-009 | Permitir cadastro individual de usuários. | Alta |
| RF-010 | Autenticar usuários com credenciais protegidas. | Alta |
| RF-011 | Permitir favoritar e remover favoritos a usuários autenticados. | Média |
| RF-012 | Criar, editar, pausar e excluir monitoramentos de usuários autenticados. | Alta |
| RF-013 | Associar palavras-chave a monitoramentos. | Alta |
| RF-014 | Relacionar notícias compatíveis aos monitoramentos. | Alta |
| RF-015 | Consultar histórico privado de resultados de monitoramento. | Alta |
| RF-016 | Executar coletas programadas. | Alta |
| RF-017 | Registrar resultado e erros das coletas. | Alta |
| RF-018 | Apresentar indicadores do sistema. | Média |
| RF-019 | Gerar notificações internas para notícias correspondentes a monitoramentos. | Alta |
| RF-020 | Enviar alertas por e-mail conforme preferências do usuário. | Alta |
| RF-021 | Permitir configurar os canais de notificação. | Alta |
| RF-022 | Consultar e marcar notificações internas como lidas. | Média |
| RF-023 | Registrar tentativas e resultados de entrega de e-mail. | Alta |

## Requisitos não funcionais
| ID | Requisito | Descrição |
|---|---|---|
| RNF-001 | Segurança | Segredos não devem ser versionados. |
| RNF-002 | Segurança | Senhas devem ser armazenadas com hash seguro e algoritmo apropriado. |
| RNF-003 | Autorização | Usuários só acessam e alteram seus recursos privados. |
| RNF-004 | Validação | Entradas devem ser validadas no backend. |
| RNF-005 | Desempenho | Consultas devem usar paginação e índices adequados. |
| RNF-006 | Resiliência | Falhas externas não apagam dados locais. |
| RNF-007 | Manutenibilidade | Código organizado por módulos e responsabilidades. |
| RNF-008 | Testabilidade | Regras e integrações devem ter testes automatizados. |
| RNF-009 | Portabilidade | Ambiente local iniciado por Docker Compose. |
| RNF-010 | Usabilidade | Interface responsiva e navegável por teclado. |
| RNF-011 | Observabilidade | Coletas, notificações e falhas devem gerar logs sem segredos. |
| RNF-012 | Privacidade | Dados pessoais devem ser minimizados e protegidos. |
| RNF-013 | Entrega | Falha no envio de e-mail não pode impedir a criação da notificação interna. |
| RNF-014 | Disponibilidade pública | Consulta, pesquisa e filtros de notícias não devem exigir autenticação. |

## Regras de negócio
- RN-001: notícia deve registrar provedor, fonte e URL original quando disponíveis.
- RN-002: deduplicação considera identificador externo e, como alternativa, URL normalizada.
- RN-003: uma notícia pode corresponder a vários monitoramentos.
- RN-004: monitoramento pertence a um usuário.
- RN-005: usuários só administram os próprios monitoramentos, favoritos e preferências.
- RN-006: somente monitoramentos ativos participam de novas avaliações.
- RN-007: uma notícia não pode ser associada duas vezes ao mesmo monitoramento.
- RN-008: falha externa deve ser registrada sem apagar dados locais.
- RN-009: a aplicação deve atribuir a publicação à fonte original.
- RN-010: coletas respeitam limites e termos do provedor.
- RN-011: correspondência inicial será textual e baseada em regras explícitas, não semântica.
- RN-012: cada pessoa terá sua própria conta, identificada por e-mail único.
- RN-013: permissões serão verificadas no backend em toda operação sobre recursos privados.
- RN-014: uma correspondência válida poderá gerar uma notificação interna e, se habilitado, uma entrega por e-mail.
- RN-015: a mesma notícia não deve gerar notificações duplicadas para o mesmo usuário e monitoramento.
- RN-016: a falha no serviço de e-mail não remove a notificação interna nem invalida o resultado do monitoramento.
- RN-017: o usuário poderá habilitar ou desabilitar os canais de notificação disponíveis.
- RN-018: a primeira integração será NewsData.io; outros provedores poderão ser adicionados por adaptadores compatíveis com o contrato interno.
- RN-019: visitantes podem consultar, pesquisar e filtrar notícias públicas sem autenticação.
- RN-020: criação e gerenciamento de monitoramentos, favoritos, notificações e preferências exigem autenticação.
- RN-021: dados privados de usuários nunca serão expostos nos endpoints públicos.
- RN-022: a API deve separar claramente operações públicas de operações autenticadas.

## Critérios de aceitação iniciais
- Visitantes conseguem listar, pesquisar e filtrar notícias sem criar conta.
- Visitantes não conseguem criar monitoramentos, favoritar notícias ou consultar recursos privados.
- Usuários autenticados conseguem utilizar recursos personalizados próprios.
- Usuários não acessam recursos privados de terceiros, mesmo manipulando IDs ou requisições.
- Consultas válidas são normalizadas; erros são tratados e registrados.
- Reprocessar a mesma resposta não cria duplicatas.
- Listagens oferecem paginação.
- Notícias compatíveis aparecem nos monitoramentos corretos.
- Uma correspondência gera no máximo uma notificação por usuário e monitoramento.
- Desativar e-mail não impede a notificação interna, e falhas de e-mail não apagam notificações.
- Dados locais continuam disponíveis durante falha externa.
