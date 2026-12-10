# Monitor de uptime · Surreal Group

Monitor do site NO AR dos dois sites oficiais, rodando no proprio GitHub. Camada separada do
CI: o CI olha o codigo; este aqui olha a URL de producao. Nenhuma parte publica nada nem toca
em producao.

## Como funciona

- A cada 15 min (e sob demanda), o workflow `monitor` bate em cada URL de [`sites.json`](sites.json).
- Nao basta HTTP 200: se o site tem `expect` em `sites.json`, a pagina real precisa conter esse
  texto. Assim uma pagina de desafio/manutencao servida como 200 (ex: anti-bot do host) nao engana
  o monitor, que senao ficaria cego a uma queda real.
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

## Alerta no celular (opcional, sem mexer no codigo)

O workflow ja sabe avisar no Discord e no WhatsApp quando um site cai e quando volta. So dispara
se o segredo existir; sem segredo, e um no-op (nao quebra). Os segredos ficam em
Settings -> Secrets and variables -> Actions do repo. Nunca no codigo nem no chat.

- **Discord (mais robusto, gratis):** no Discord, Editar canal -> Integracoes -> Webhooks ->
  Novo webhook -> Copiar URL. Salve essa URL no segredo de repo `DISCORD_WEBHOOK`. Pronto: o push
  chega no app do Discord no celular.
- **WhatsApp (via CallMeBot, servico terceiro gratis):** envie `I allow callmebot to send me
  messages` para o numero do CallMeBot (+34 644 51 95 23) pelo WhatsApp; ele responde com um
  `apikey`. Salve `CALLMEBOT_PHONE` (seu numero com DDI, ex: `+5527981214446`) e `CALLMEBOT_APIKEY`.
  Observacao honesta: e um intermediario terceiro, menos "oficial" e com limite de volume; serve
  bem para alerta de queda.

## Limite honesto e upgrade maior

- O cron do GitHub tem granularidade grossa (pode atrasar 5 a 15 min). E um alerta de "o site
  esta fora ha um tempo", nao sub-minuto. Para um site institucional, atende.
- Para deteccao sub-5-min com alerta oficial em varios canais, a camada ideal e um servico
  dedicado (UptimeRobot, Better Stack). Precisa de uma conta gratis do dono · fica como opcao.
