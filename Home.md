# healthcheck-wordpress

Plugin WordPress da Controle Online que responde o healthcheck no **mesmo contrato** do
[healthcheck-sdk](https://github.com/ControleOnline/healthcheck-sdk) e se registra sozinho nos monitores
do [monitor-service](https://github.com/ControleOnline/monitor-service) (`c3po`, `r2d2`...).

- Task: [app-community#1857](https://github.com/ControleOnline/app-community/issues/1857) (épica #1848)
- Código aberto (MIT). Nenhum segredo no repositório.

## Páginas

- [[Instalacao]]: requisitos, download do zip e configuração no wp-admin.
- [[Endpoint]]: `/wp-json/controleonline/v1/health` (contrato 1.1), métricas do servidor via WP-Cron,
  `healthcheck.json` e o que nunca é exposto.
- [[Auto-registro]]: quando registra, retry pelo WP-Cron e situação na tela.
- [[Fluxo-de-release]]: branches, RC, tag e zip.
