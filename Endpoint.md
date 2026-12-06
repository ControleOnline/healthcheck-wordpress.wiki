# Endpoint

`GET /wp-json/controleonline/v1/health` (público, `Cache-Control: no-store`).

- `200` com `status: ok`; `503` com `status: down` quando o banco do WordPress não responde (`SELECT 1`).
- Corpo no contrato v1 do SDK (`schema/health.schema.json`): `status`, `version`, `timestamp`,
  `checks.database` (`status`, `duration_ms`) e, quando legíveis, `memory`, `cpu` (load average) e `disk`.
  Blocos que a hospedagem não deixa ler são omitidos.
- `version` é a **Versão do site** configurada (ou `unknown`).

Nunca aparece: versão do WordPress, do PHP ou de plugins, caminhos do servidor, mensagens de erro do banco,
usuários ou tokens. Os testes validam a resposta contra uma cópia do schema do SDK em `tests/fixtures/`
(atualize a cópia quando o contrato mudar).
