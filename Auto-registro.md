# Auto-registro

`POST {monitor}/monitor/register` com `Authorization: Bearer <token>` e o corpo do contrato
`registration.schema.json` do SDK: `url` (o endpoint REST do site), `name`, `client`, `environment`,
`version` (se configurada) e `sdk` (`controleonline/healthcheck-wordpress` + versão do plugin, que só o monitor vê).
HTTP pela API do WordPress (`wp_remote_post`, timeout 10 s, sem redirecionamento).

## Quando registra

- Ao **ativar** o plugin e ao **salvar** a configuração (uma vez por salvamento, no fim da requisição).
- Botão **Registrar agora** na tela.
- Evento diário do WP-Cron (`cohc_register_daily`) renova o registro.

## Falhas (sem processo longo)

| Resposta | Situação | Próxima tentativa |
|---|---|---|
| 200/201 | registrado | renovação em 24 h |
| erro de conexão, 5xx, 429 | erro | WP-Cron `cohc_register_retry`: 5 min, 15 min, 1 h, depois a cada 6 h |
| outros 4xx (token ou dados errados) | recusado | só ao salvar de novo (ou em 24 h) |

A tabela "Registro nos monitores" mostra situação, último envio e próxima tentativa por monitor.
O token nunca vai para a situação gravada, para a tela ou para o corpo da requisição.

O WP-Cron depende de visitas ao site; em sites sem tráfego a tentativa acontece na próxima visita.
