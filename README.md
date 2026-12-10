# Monitor de uptime · Surreal Group

Monitor do site NO AR dos dois sites oficiais, rodando no proprio GitHub. Camada separada do
CI: o CI olha o codigo; este aqui olha a URL de producao. Nenhuma parte publica nada nem toca
em producao.

## Como funciona

- A cada 15 min (e sob demanda), o workflow `monitor` bate em cada URL de [`sites.json`](sites.json).
- Faz 3 tentativas antes de considerar um site fora, para nao alarmar por soluco passageiro.
- Grava o resultado em `history/<slug>.csv` (`data,codigo,tempo,up`).
- Se um site cai, **abre uma issue** (rotulo `downtime:<slug>`). Voce recebe pela notificacao
  do GitHub (e-mail). Quando o site volta, a issue **fecha sozinha**.
- Nao usa nenhum segredo nem conta de terceiro: so o token padrao do proprio Actions.

## Por que o repo e publico

Actions em repo publico e gratis e ilimitado, entao o monitor roda sem gastar a cota do plano.
O repo nao guarda nada sensivel: so duas URLs que ja sao publicas e o historico de status.

## Adicionar ou tirar um site

Edite [`sites.json`](sites.json) (`name` e `url`) e faca commit. Pronto.

## Limite honesto e upgrades

- O cron do GitHub tem granularidade grossa (pode atrasar 5 a 15 min). E um alerta de "o site
  esta fora ha um tempo", nao sub-minuto. Para um site institucional, atende.
- Para deteccao sub-5-min e alerta em Discord, WhatsApp ou SMS, a camada ideal e um servico
  dedicado (UptimeRobot, Better Stack). Precisa de uma conta gratis do dono · fica como opcao.
- Para alertar tambem no Discord daqui: crie o segredo de repo `DISCORD_WEBHOOK` e peca para
  somar o passo de POST no workflow (hoje ele so abre issue, que ja notifica sem segredo).
