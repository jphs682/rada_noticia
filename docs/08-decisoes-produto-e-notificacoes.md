# 8. Decisões de produto e notificações

Este documento registra as escolhas de produto aprovadas para orientar os requisitos, a arquitetura e a implementação. Detalhes operacionais ainda pendentes estão identificados como decisões a validar.

## DEC-PROD-001 — Acesso individual
**Escolha:** qualquer pessoa poderá criar uma conta individual.

### Consequências
- O sistema será multiusuário.
- Cada conta terá seus próprios monitoramentos, palavras-chave associadas, favoritos e preferências.
- O e-mail será único por conta.
- O backend deverá validar a propriedade do recurso em toda operação privada; não basta ocultar dados na interface.
- Deverá existir papel administrativo separado do papel de usuário comum.
- Senhas serão armazenadas somente como hash seguro.

### Ainda precisa ser definido
- Se o cadastro será aberto imediatamente ou sujeito a confirmação de e-mail.
- Fluxo de recuperação e alteração de senha.

## DEC-PROD-002 — Alertas internos e por e-mail
**Escolha:** oferecer os dois canais de notificação.

### Notificação interna
- Será exibida no painel do usuário.
- Poderá ser marcada como lida.
- Permanecerá disponível mesmo que o envio de e-mail falhe.

### E-mail
- Será enviado quando o canal estiver habilitado nas preferências do usuário.
- Terá registro de status, tentativas, data de envio e erro resumido.
- Falhas temporárias poderão ser reprocessadas de forma limitada.
- O sistema deverá evitar envios duplicados.

### Preferências
Na primeira versão, cada usuário poderá habilitar ou desabilitar os canais interno e e-mail. A possibilidade de configurar frequência (imediato ou resumo periódico) será avaliada para uma etapa posterior.

### Regras de disparo
- Uma correspondência entre notícia e monitoramento poderá gerar uma notificação para o proprietário daquele monitoramento.
- Uma mesma notícia não deverá gerar notificações duplicadas para o mesmo usuário e monitoramento.
- A criação da notificação e a entrega de e-mail serão processos separados.
- O usuário deverá poder alterar suas preferências sem perder o histórico de notificações já criado.

## DEC-PROD-003 — Expansão de fontes
**Escolha:** começar com NewsData.io e preparar a arquitetura para outros provedores.

### Consequências
- A primeira versão terá somente NewsData.io como integração ativa.
- O backend definirá um contrato interno comum para provedores.
- Cada integração terá um adaptador que converte a resposta externa para o modelo interno.
- Regras de notícia, deduplicação e monitoramento não deverão depender do formato JSON de um provedor específico.
- Novos provedores serão adicionados em etapas futuras, após avaliação de custo, qualidade, cobertura, limites e direitos de uso.

## DEC-PROD-004 — Consulta pública e recursos personalizados autenticados
**Escolha:** notícias poderão ser consultadas sem cadastro; funcionalidades personalizadas exigirão login.

### Visitantes poderão
- Listar notícias disponíveis.
- Consultar detalhes públicos de uma notícia.
- Pesquisar notícias.
- Aplicar filtros públicos e navegar pelos resultados paginados.

### Usuários autenticados poderão, além das funções públicas
- Criar e gerenciar seus próprios monitoramentos e palavras-chave.
- Favoritar e remover favoritos.
- Consultar seu histórico privado de monitoramento.
- Consultar e marcar notificações como lidas.
- Configurar alertas internos e por e-mail.
- Gerenciar os dados da própria conta.

### Regras de segurança
- Endpoints públicos retornarão somente dados destinados à consulta pública.
- Recursos privados exigirão autenticação e autorização no backend.
- O backend verificará a propriedade do recurso em toda operação; não confiará em IDs enviados pelo cliente.
- Visitantes não poderão consultar dados pessoais, monitores, favoritos, notificações ou preferências de outros usuários.

### Critérios de aceite
- Uma pessoa sem conta consegue listar, pesquisar, filtrar e consultar notícias.
- Uma pessoa sem conta não consegue criar monitores, favoritos ou acessar notificações.
- Usuários autenticados só acessam seus próprios recursos privados.
- A interface identifica claramente ações que exigem login e direciona o visitante ao cadastro ou à autenticação.

## Impactos no modelo de dados
O modelo conceitual deverá contemplar:
- Preferências de notificação por usuário.
- Notificações internas vinculadas ao usuário e, quando aplicável, à notícia e ao monitoramento.
- Entregas por canal com status e histórico de tentativas.
- Restrições de unicidade para evitar notificações e entregas duplicadas.

A consulta pública de notícias não exige conta nem cria uma relação de propriedade entre visitante e notícia.

## Decisões ainda em aberto
1. O cadastro exigirá confirmação de e-mail?
2. Os alertas serão imediatos na primeira versão ou haverá resumo periódico?
3. Qual serviço de e-mail será utilizado?
4. Qual política de retenção será aplicada às notificações e aos registros de entrega?
5. Quais campos de notícia serão exibidos publicamente, respeitando o contrato e os direitos do provedor?
