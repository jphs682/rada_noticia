# 2. Requisitos do sistema

## Atores
| Ator | Responsabilidade |
|---|---|
| Visitante | Acessa áreas públicas de notícias. |
| Usuário | Gerencia favoritos e monitoramentos próprios. |
| Administrador | Consulta recursos administrativos e operacionais. |
| Provedor externo | Disponibiliza dados de notícias. |
| Agendador | Inicia coletas programadas. |

## Requisitos funcionais
| ID | Requisito | Prioridade |
|---|---|---|
| RF-001 | Consultar notícias por provedor externo. | Alta |
| RF-002 | Normalizar e armazenar notícias. | Alta |
| RF-003 | Evitar inserção de notícias duplicadas. | Alta |
| RF-004 | Listar notícias armazenadas. | Alta |
| RF-005 | Pesquisar notícias por texto. | Alta |
| RF-006 | Filtrar por metadados disponíveis. | Média |
| RF-007 | Exibir fonte e link original. | Alta |
| RF-008 | Paginar resultados. | Alta |
| RF-009 | Cadastrar e autenticar usuários. | Alta |
| RF-010 | Permitir favoritar e remover favoritos. | Média |
| RF-011 | Criar, editar, pausar e excluir monitoramentos. | Alta |
| RF-012 | Associar palavras-chave a monitoramentos. | Alta |
| RF-013 | Relacionar notícias compatíveis aos monitoramentos. | Alta |
| RF-014 | Consultar histórico de resultados. | Alta |
| RF-015 | Executar coletas programadas. | Alta |
| RF-016 | Registrar resultado e erros das coletas. | Alta |
| RF-017 | Apresentar indicadores do sistema. | Média |

## Requisitos não funcionais
| ID | Requisito | Descrição |
|---|---|---|
| RNF-001 | Segurança | Segredos não devem ser versionados. |
| RNF-002 | Segurança | Senhas devem ser armazenadas com hash seguro. |
| RNF-003 | Autorização | Usuários só acessam seus recursos privados. |
| RNF-004 | Validação | Entradas devem ser validadas no backend. |
| RNF-005 | Desempenho | Consultas devem usar paginação e índices adequados. |
| RNF-006 | Resiliência | Falhas externas não apagam dados locais. |
| RNF-007 | Manutenibilidade | Código organizado por módulos e responsabilidades. |
| RNF-008 | Testabilidade | Regras e integrações devem ter testes automatizados. |
| RNF-009 | Portabilidade | Ambiente local iniciado por Docker Compose. |
| RNF-010 | Usabilidade | Interface responsiva e navegável por teclado. |
| RNF-011 | Observabilidade | Coletas e falhas devem gerar logs sem segredos. |

## Regras de negócio
- RN-001: notícia deve registrar provedor, fonte e URL original quando disponíveis.
- RN-002: deduplicação considera identificador externo e, como alternativa, URL normalizada.
- RN-003: uma notícia pode corresponder a vários monitoramentos.
- RN-004: monitoramento pertence a um usuário.
- RN-005: usuários só administram os próprios monitoramentos e favoritos.
- RN-006: somente monitoramentos ativos participam de novas avaliações.
- RN-007: uma notícia não pode ser associada duas vezes ao mesmo monitoramento.
- RN-008: falha externa deve ser registrada sem apagar dados locais.
- RN-009: a aplicação deve atribuir a publicação à fonte original.
- RN-010: coletas respeitam limites e termos do provedor.
- RN-011: correspondência inicial será textual e baseada em regras explícitas, não semântica.

## Critérios de aceitação iniciais
- Consultas válidas são normalizadas; erros são tratados e registrados.
- Reprocessar a mesma resposta não cria duplicatas.
- Listagens oferecem paginação.
- Usuários não acessam recursos privados de terceiros.
- Notícias compatíveis aparecem nos monitoramentos corretos.
- Dados locais continuam disponíveis durante falha externa.