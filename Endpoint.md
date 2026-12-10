# Endpoint

`GET /wp-json/controleonline/v1/health` (público, `Cache-Control: no-store`).

- `200` com `status: ok`; `503` com `status: down` quando o banco do WordPress não responde (`SELECT 1`).
- Corpo no **contrato 1.1** do SDK
  ([Contrato](https://github.com/ControleOnline/healthcheck-sdk/wiki/Contrato), `schema/health.schema.json`):
  `status`, `version`, `timestamp`, `contract`, `checks.database` (`status`, `duration_ms`), `collected_at`,
  `collected_age_seconds` e os blocos `host`, `memory`, `cpu`, `disk` (uso e I/O) e `logs`.
- Todos os campos das métricas aparecem sempre. O que a hospedagem não deixa ler volta `null`, sem erro.
- `version` é a **Versão do site** configurada (ou `unknown`).

Nunca aparecem a versão do WordPress, do PHP ou de plugins, caminhos do servidor, nomes de arquivos de log,
variáveis de ambiente, mensagens de erro do banco, usuários ou tokens. Os testes validam a resposta contra uma
cópia do schema do SDK em `tests/fixtures/`. Atualize a cópia quando o contrato mudar.

## Métricas do servidor (sem coleta por requisição)

Para o endpoint não pesar em ataques, as métricas **não são coletadas na requisição**:

- O **WP-Cron** roda o evento `cohc_collect_metrics` a cada minuto (agenda `cohc_minute`). Ele coleta e
  grava `wp-content/uploads/controleonline-healthcheck/metrics.json` com escrita atômica: arquivo temporário e
  depois `rename`. A pasta recebe `index.php` e `.htaccess` que bloqueiam o acesso no Apache.
- O endpoint só **lê** esse arquivo e informa `collected_at` (ISO-8601 com fuso) e `collected_age_seconds`.
- Se o arquivo não existir ou tiver mais de 60 s, uma requisição pode disparar **uma** coleta, com lock não
  bloqueante e no máximo uma tentativa por minuto. As demais leem o arquivo atual.
- Se a coleta parar, o endpoint continua respondendo, com a idade dos dados crescendo.

O WP-Cron depende de visitas. Em site com pouco tráfego ou com `DISABLE_WP_CRON`, use o cron do sistema:

```cron
* * * * * curl -s https://seu-site/wp-cron.php?doing_wp_cron >/dev/null
# ou, com WP-CLI:
* * * * * cd /caminho/do/wordpress && wp cron event run cohc_collect_metrics --quiet
```

## Configuração (`healthcheck.json`)

Mesmo formato do SDK ([Configuracao](https://github.com/ControleOnline/healthcheck-sdk/wiki/Configuracao)).
O plugin procura o arquivo na constante `COHC_CONFIG_FILE` do `wp-config.php` ou, sem ela, em
`wp-content/healthcheck.json`. Prefira a constante apontando para fora da pasta pública.

```json
{
  "disk": ".",
  "logs": {"debug": "debug.log", "php": "/home/usuario/logs/php_errors.log"},
  "logs_max_files": 2000
}
```

Padrão sem arquivo: disco da raiz do WordPress e `logs = {"debug": <WP_DEBUG_LOG ou wp-content/debug.log>}`.
Caminhos relativos partem da pasta do arquivo.
