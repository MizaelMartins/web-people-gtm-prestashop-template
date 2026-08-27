# Web People — Template GTM para PrestaShop

Versão **v2026.08.27**.

Container do Google Tag Manager (Web + Server-side) pronto para rastrear o funil completo de ecommerce de uma loja PrestaShop — GA4, Meta Ads (Pixel + Conversions API) e Google Ads (conversão + remarketing), com tagging server-side via [Stape](https://stape.io) e um banner de consentimento (Consent Mode v2) já embutido.

Isso não é um exemplo teórico. É a estrutura que a Web People usa de verdade em contas de clientes reais, exportada, limpa de qualquer dado de cliente e organizada para qualquer loja importar e adaptar.

## O que vem rastreado

Os dois containers cobrem o funil inteiro, do primeiro clique até a compra:

| Evento | GA4 | Meta (Pixel + CAPI) | Google Ads |
|---|:-:|:-:|:-:|
| `page_view` | ✅ | ✅ | ✅ |
| `view_item_list` | ✅ | — | — |
| `view_item` | ✅ | ✅ | ✅ |
| `add_to_cart` | ✅ | ✅ | ✅ |
| `view_cart` | ✅ | ✅ | ✅ (remarketing) |
| `begin_checkout` | ✅ | ✅ | ✅ |
| `add_shipping_info` | ✅ | ✅ | ✅ (remarketing) |
| `add_payment_info` | ✅ | ✅ | ✅ (remarketing) |
| `purchase` | ✅ | ✅ | ✅ |
| `remove_from_cart` | ✅ | ✅ (server) | ✅ (remarketing) |

Cada evento no lado servidor sai deduplicado (`event_id` compartilhado entre pixel e CAPI), com dados de correspondência (nome, e-mail, telefone, endereço) hasheados para melhorar o *match rate* no Meta e nas Enhanced Conversions do Google Ads.

## Por que server-side

Rastrear só pelo navegador perde dado: bloqueadores de anúncio, Safari/iOS cortando cookies de terceiros, extensões de privacidade. Rodar o container server-side (via Stape, primeira parte, no seu próprio domínio) resolve a maior parte disso — o evento sai do seu servidor, não do navegador do visitante, e chega mais completo em cada plataforma.

## Estrutura

```text
gtm/
  web-container.json      → importar no container Web (GTM-XXXXXXX)
  server-container.json   → importar no container Server-side (GTM-XXXXXXX)
```

Os dois arquivos estão no formato oficial de exportação do GTM (`exportFormatVersion: 2`), prontos para importar direto pela interface.

## Como importar

1. No GTM, crie (ou abra) o container Web e o container Server-side.
2. **Admin → Import Container** → selecione o arquivo `.json` correspondente.
3. Escolha um workspace vazio (ou novo) e **Merge** com a opção "Rename conflicting tags, triggers, and variables".
4. Revise o workspace antes de publicar — nada aqui publica sozinho.

## O que você precisa preencher

Todo dado específico de conta foi trocado por um placeholder em maiúsculas, fácil de encontrar (`Ctrl+F` por `COLOQUE_` ou `SEU_`). Os principais pontos:

| Placeholder | Onde | O que colocar |
|---|---|---|
| `COLOQUE_SEU_G-XXXXXXXXXX_AQUI` | variável `id-ga4-measurement-id` (Web e Server) | seu Measurement ID do GA4 |
| `COLOQUE_SEU_PIXEL_ID_META_ADS_AQUI` | variável `id-meta-ads-pixel` (Web e Server) | seu Pixel ID do Meta |
| `COLOQUE_SEU_TOKEN_DE_ACESSO_DA_CONVERSIONS_API_AQUI` | variável `meta-capi-access-token` (Server) | seu token de acesso da Conversions API — gere em Gerenciador de Eventos → Configurações → Conversions API |
| `COLOQUE_SEU_ID_DE_CONVERSAO_GOOGLE_ADS_AQUI` | variável `id-google-ads-conversion-id` (Web e Server) | seu ID de conversão do Google Ads (o número depois de `AW-`) |
| `COLOQUE_SEU_LABEL_DE_CONVERSAO_*_AQUI` | variáveis `id-google-ads-*-label` (Server) | os *labels* de cada ação de conversão configurada no Google Ads |
| `AW-COLOQUE_SEU_ID_AQUI` / tag `google-tag-config-ads-conversion-01` | Web | seu `AW-XXXXXXXXXX` completo |
| `https://COLOQUE-SEU-SUBDOMINIO-STAPE-AQUI.com` | variável `api-transport-url` (Web) e config do container Server | o domínio do seu servidor Stape (ou outro tagging server first-party) |
| `.COLOQUE-SEU-DOMINIO-AQUI.com` | tag `custom-html-attribution-layer-02` (Web) | seu domínio, com o ponto na frente (`.minhaloja.com.br`) |
| `https://COLOQUE-SEU-DOMINIO-AQUI.com` | tag `google-ads-conversion-linker-00` (Web) | os domínios da sua loja no *linker* de conversão |

O banner de consentimento (`custom-html-consent-banner-es-03`) está em espanhol — é o texto original usado na loja de origem. Traduza o HTML se sua loja for em outro idioma; a lógica (Consent Mode v2, cookie de 180 dias, `consent_loaded`/`consent_granted`) já funciona pronta.

## Não quer mexer nisso sozinho?

Esse template é o ponto de partida — mas configurar tudo certo (contas, domínios, testes de ponta a ponta em cada plataforma, checkout real) toma tempo e é fácil errar um detalhe que some com metade dos seus dados de conversão sem avisar. É basicamente o trabalho que fazemos o dia inteiro.

**A Web People monta isso na sua loja, do zero ou em cima do que você já tem:** [agenciawebpeople.com.br](https://agenciawebpeople.com.br/)

## Licença

MIT. Baixe, use, adapte, revenda como quiser — sem garantia. Veja [LICENSE](LICENSE).
