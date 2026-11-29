# 1. Visão geral

## Identificação
- Nome: Radar de Notícias.
- Tipo: aplicação web de agregação e monitoramento.
- Idioma inicial: português (Brasil).
- Fase: planejamento.

## Contexto e problema
Acompanhar notícias exige consultar diferentes portais. Pesquisar repetidamente um assunto também dificulta manter um histórico organizado. O Radar de Notícias pretende centralizar publicações de fontes externas e permitir que cada usuário acompanhe temas de interesse.

## Objetivo geral
Desenvolver uma aplicação web capaz de agregar notícias e monitorar assuntos por palavras-chave, com armazenamento, pesquisa, histórico e indicadores.

## Objetivos específicos
- Integrar o backend a um provedor de notícias.
- Normalizar e persistir metadados das publicações.
- Evitar notícias duplicadas.
- Disponibilizar pesquisa, filtros e paginação.
- Permitir consulta pública de notícias.
- Permitir cadastro, autenticação e favoritos.
- Permitir criar e gerenciar monitoramentos.
- Relacionar notícias aos termos monitorados.
- Enviar notificações internas e alertas por e-mail.
- Registrar execuções e falhas de coleta.

## Público-alvo
Pessoas interessadas em acompanhar notícias de diferentes fontes, estudantes e profissionais que desejam acompanhar temas específicos.

## Modelo de acesso
A consulta ao conteúdo jornalístico agregado será pública, sem exigir criação de conta. Recursos personalizados exigirão autenticação. Visitantes poderão consultar, pesquisar e filtrar notícias; somente usuários autenticados poderão criar monitoramentos, gerenciar palavras-chave, favoritar notícias, configurar notificações e acessar recursos da própria conta.

## Escopo
### Agregador público
- Listagem de notícias coletadas.
- Pesquisa textual e filtros por categoria, fonte, idioma, país e período, quando suportados.
- Exibição dos metadados disponíveis e link para a publicação original.
- Paginação dos resultados.

### Recursos de usuário autenticado
- Cadastro, autenticação e perfil básico.
- Favoritos privados por usuário.
- Criar, editar, pausar, reativar e excluir monitoramentos.
- Associar uma ou mais palavras-chave a cada monitoramento.
- Relacionar notícias compatíveis e consultar histórico.
- Configurar notificações internas e por e-mail.

### Administração
- Consulta administrativa ao histórico e às falhas de coleta.
- Indicadores operacionais derivados dos dados armazenados.

## Fora do escopo inicial
- Republicação integral de matérias protegidas.
- Hospedagem ou redistribuição de imagens sem autorização.
- Produção automática de notícias ou verificação de veracidade.
- Análise de sentimento ou classificação ideológica.
- Aplicativos nativos e arquitetura de microsserviços.

## Premissas e restrições
- NewsData.io será o primeiro provedor integrado.
- Recursos, filtros, histórico, atualização e limites dependem do plano e dos termos vigentes.
- A coleta será centralizada no backend.
- Dados locais continuarão consultáveis durante indisponibilidade do provedor.
- O sistema identificará a fonte e direcionará o usuário à publicação original.
- Recursos personalizados e dados pessoais exigirão autenticação e autorização.
