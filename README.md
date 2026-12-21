# Asked Arquitetura + Design

Site de arquitetura e design, pronto a vender na SITIDY. O site fica na raiz deste repositório.

- `index.html` — site: hero, 5 áreas de foco, processo, portefólio com 6 projetos, novidades, contacto e chat
- `admin.html` — painel do comprador: textos, hero e todas as fotos por ficheiro, áreas, projetos, novidades, pedidos, clientes, chat e preço da consulta
- `assets/` — imagens reais do site (24)
- `api/checkout-stk.js` — pagamento da consulta por M-Pesa via Zumbo (função de servidor)
- `supabase/migrations/0001_asked.sql` — tabelas de conteúdo, pedidos, clientes, chat e pagamentos

## Pagamento

Definir no servidor (nunca neste repositório): `ZUMBO_API_KEY`, `ZUMBO_MERCHANT_ID`, `ZUMBO_WALLET_MPESA` e `ZUMBO_WEBHOOK_SECRET`. Sem estas variáveis, o pagamento da consulta mostra que ainda não está ligado.

## Notas

- Até o Supabase estar ligado, o painel guarda edições, pedidos, clientes e chat no aparelho.
- Contactos e WhatsApp são editáveis no painel.
