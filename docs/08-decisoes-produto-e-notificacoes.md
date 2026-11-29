# 8. Decisões de produto e notificações

Este documento registra as escolhas de produto aprovadas para orientar os requisitos, a arquitetura e a implementação do Radar de Notícias. Detalhes operacionais ainda pendentes estão identificados como decisões a validar.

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
- Quais páginas de notícias serão públicas para visitantes.
- Quais funcionalidades exigirão autenticação.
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

## Impactos no modelo de dados
O modelo conceitual deverá contemplar:
- Preferências de notificação por usuário.
- Notificações internas vinculadas ao usuário e, quando aplicável, à notícia e ao monitoramento.
- Entregas por canal com status e histórico de tentativas.
- Restrições de unicidade para evitar notificações e entregas duplicadas.

## Critérios de aceite
- Uma conta não consegue consultar ou alterar monitores e favoritos de outra conta.
- Um usuário consegue habilitar e desabilitar notificações internas e e-mail.
- Uma correspondência cria a notificação interna sem depender do serviço de e-mail.
- Falha de e-mail é registrada e não interrompe coleta ou monitoramento.
- Reprocessar um evento não gera alertas duplicados.
- A integração inicial usa NewsData.io por meio do adaptador definido.
- O modelo interno permite adicionar outro provedor sem alterar os módulos centrais de notícias e monitoramento.

## Decisões ainda em aberto
1. A navegação e consulta de notícias será pública ou exigirá login?
2. O cadastro exigirá confirmação de e-mail?
3. Os alertas serão imediatos na primeira versão ou haverá resumo periódico?
4. Qual serviço de e-mail será utilizado?
5. Qual política de retenção será aplicada às notificações e aos registros de entrega?
