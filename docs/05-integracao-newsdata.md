# 5. Integração com a NewsData.io

## Objetivo
A NewsData.io será o primeiro provedor externo. Toda comunicação será realizada pelo backend Spring Boot. Documentação oficial: https://newsdata.io/documentation

## Endpoint inicial
```http
GET https://newsdata.io/api/2/news
```
A autenticação e os parâmetros devem seguir a documentação vigente. A API Key será configurada por variável de ambiente, nunca no frontend ou no repositório.

## Parâmetros de consulta
| Parâmetro | Uso esperado |
|---|---|
| apikey | Credencial da integração |
| q | Busca por texto ou palavra-chave |
| country | País |
| language | Idioma |
| category | Categoria |
| from_date / to_date | Intervalo de publicação, conforme disponibilidade |
| size | Quantidade de resultados solicitados |
| page | Continuação da paginação, conforme mecanismo do provedor |

A implementação deverá validar nomes, formatos, combinações e limites diretamente na documentação atual. Nem todos os parâmetros estão necessariamente disponíveis em todos os planos.

## Fluxo de integração
1. Serviço interno recebe uma busca ou tarefa programada.
2. Adaptador monta a requisição.
3. Backend envia a API Key de forma segura.
4. Resposta HTTP é validada.
5. JSON é convertido para DTOs externos.
6. DTOs são mapeados para entidades internas.
7. Notícias são persistidas com deduplicação.
8. Execução é registrada.

## Separação de modelos
Não utilizar objetos da NewsData.io diretamente como entidades JPA ou contratos públicos da API Radar. Criar interface NewsProvider e implementação NewsDataProvider, com DTOs próprios para o formato externo.

## Paginação e limites
A paginação deve respeitar o mecanismo de continuação retornado pelo provedor. Controlar máximo de páginas e volume por execução. O consumo depende do endpoint, parâmetros, plano e regras vigentes.

Medidas de controle:
- Centralizar consultas no backend.
- Não gerar uma chamada externa a cada acesso de usuário.
- Persistir resultados para reutilização.
- Programar coletas compatíveis com o plano.
- Registrar requisições e resultados.
- Reduzir ou interromper coletas ao atingir limites configurados.
- Usar cache quando apropriado.

## Erros e resiliência
Distinguir falhas de rede, timeout, autenticação, limite de créditos, parâmetros inválidos, respostas inesperadas e indisponibilidade. Retentativas devem ser limitadas e aplicadas apenas a falhas transitórias. Dados locais devem ser preservados.

## Mapeamento de dados
Mapear, quando fornecidos: identificador externo, título, descrição, URL original, imagem, fonte, categoria, idioma, país, data de publicação e data de coleta. Campos opcionais podem estar ausentes.

## Direitos de uso
Disponibilidade via API não significa autorização para republicar integralmente matérias ou redistribuir imagens. Priorizar metadados permitidos, atribuição da fonte e link para a publicação original, respeitando termos do provedor e direitos dos publicadores.

## Configuração de ambiente
```dotenv
NEWSDATA_API_KEY=
NEWSDATA_BASE_URL=https://newsdata.io/api/2
NEWSDATA_TIMEOUT_SECONDS=20
```
O arquivo real de ambiente não deve ser commitado. Manter apenas .env.example sem credenciais.

## Referências
- https://newsdata.io/
- https://newsdata.io/documentation
- https://newsdata.io/documentation/news-api
- https://newsdata.io/documentation/api-credit-limits

Limites e recursos devem ser conferidos novamente na implementação, pois podem mudar conforme o plano e as políticas do serviço.