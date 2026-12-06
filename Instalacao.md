# Instalação

## Requisitos

- WordPress **6.0+** e PHP **7.4+** (CI testa 7.4, 8.1 e 8.4).
- Levantamento dos sites da Controle Online (dez/2026): o site institucional roda PHP 8.5; a versão do
  WordPress não é exposta publicamente. Por isso o piso ficou conservador (WP 6.0 / PHP 7.4), cobrindo sites
  antigos em hospedagem compartilhada.

## Instalar

1. Baixe `healthcheck-controleonline.zip` da última versão em
   [Releases](https://github.com/ControleOnline/healthcheck-wordpress/releases).
2. wp-admin → **Plugins → Adicionar novo → Enviar plugin** → ativar.
3. **Configurações → Healthcheck**:
   - **Monitores**: uma URL por linha (`https://c3po.controleonline.com`, `https://r2d2.controleonline.com`).
   - **Cliente**: identificador da empresa no monitor (o mesmo slug do arquivo `config/clients/<cliente>.yaml`).
   - **Token de registro**: gerado pelo company-admin no monitor (Configurações → SDK de healthcheck).
     O campo é só de escrita: depois de salvo, a tela mostra apenas "Token configurado".
   - **Nome do serviço** (padrão: nome do site), **Ambiente** (padrão `production`) e **Versão do site** (opcional).
4. **Salvar e registrar**: o plugin se registra na hora em todos os monitores e mostra a situação de cada um.

Desinstalar remove as opções e os eventos do WP-Cron.
