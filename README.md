# Impulso — loja virtual

Loja esportiva (basquete, futebol e corrida) em HTML, CSS e JavaScript puros, sem etapa de build, com um servidor Node.js sem dependências para frete, pagamentos e newsletter.

## Como rodar

**Só a vitrine:** abra `index.html` no navegador. A navegação, os filtros, a página de produto, os favoritos, o carrinho e o checkout funcionam. Frete, pagamento e newsletter mostram que não estão ativos.

**Com o servidor (Node.js 18 ou mais recente):**

```bash
cp server/.env.example server/.env   # preencha os tokens
node server/server.js                # http://localhost:3000
```

Ao iniciar, o servidor informa se o frete e o pagamento estão configurados.

## Páginas

| Página | URL |
|---|---|
| Início (carrossel 3D) | `index.html` |
| Vitrine de categoria | `categoria.html?c=camisas-de-times` · `camisetas` · `shorts` · `calcados` · `corrida` · `acessorios` · `roupas` |
| Busca | `categoria.html?c=busca&q=termo` |
| Favoritos | `categoria.html?c=favoritos` |
| Produto | `produto.html?p=<slug>&cor=<id-da-cor>` |
| Checkout | `checkout.html` |

Os filtros ficam na URL e podem ser compartilhados, por exemplo `categoria.html?c=calcados&modalidade=corrida&max=500`.

## Estrutura

```
index.html, categoria.html, produto.html, checkout.html
css/styles.css          design system + landing
css/shop.css            componentes de loja
js/config.js            regras comerciais (parcelas, frete grátis, trocas, formas de pagamento)
js/data/products.js     ÚNICA fonte de produtos e categorias (front e servidor leem este arquivo)
js/product-art.js       ilustrações provisórias de produto, por variante de cor
js/core.js              formatação R$, catálogo, carrinho, favoritos, CEP, cliente da API
js/layout.js            barra de avisos, header, footer, carrinho lateral, busca, modais
js/ui.js                card de produto, seleção de variantes, visualização rápida, frete
js/pages/*.js           lógica de cada página
server/server.js        API + arquivos estáticos
```

## O que precisa ser configurado

1. **Frete (Melhor Envio):** preencha `MELHOR_ENVIO_TOKEN`, `CEP_ORIGEM` e `MELHOR_ENVIO_USER_AGENT` em `server/.env`. A cotação usa o CEP de origem, o CEP de destino, o peso e as dimensões de cada produto (`weightKg` e `dimensionsCm`). Use o sandbox até validar e depois troque `MELHOR_ENVIO_URL` para produção.
2. **Pagamento (Mercado Pago):** preencha `MERCADO_PAGO_ACCESS_TOKEN`.
   - Pix: QR Code e código "copia e cola".
   - Cartão: o cliente paga no Checkout Pro, em ambiente seguro, e a loja nunca recebe o número do cartão.
   - Boleto: ative `MERCADO_PAGO_BOLETO=true` e `paymentMethods.boleto` em `js/config.js`.
   - Em produção, use `SITE_URL` com https para receber os webhooks.
3. **Política de trocas:** escreva o texto oficial em `IMP.policies.exchange` (`js/layout.js`). Hoje o modal mostra só o texto-base e avisa que a política está em definição.
4. **Regras comerciais:** o frete grátis (R$ 299), as parcelas (6x) e o prazo de troca (30 dias) ficam em `js/config.js`. O frete grátis e as parcelas também ficam em `server/.env` e precisam ter os mesmos valores nos dois lugares.

Sem essas credenciais, nenhum valor de frete é inventado e nenhum pagamento é simulado: o checkout avisa o cliente e não cria o pedido.

## Conteúdo provisório (substituir antes de publicar)

- **Catálogo demonstrativo:** nomes, preços e estoques em `js/data/products.js` são ilustrativos, e o rodapé exibe esse aviso. Ao cadastrar os produtos reais, mude `demoCatalog` para `false`. As avaliações começam vazias.
- **Fotos de produto:** cada cor aceita `images: ['frente.jpg', 'costas.jpg', 'lateral.jpg', 'em-uso.jpg']`. Sem fotos, o site usa ilustrações vetoriais geradas para a variante.
- **Organização das imagens:** `assets/hero` (fotos dos slides, 686×860, e o pé que transborda em PNG transparente, 686×150), `assets/categorias` (cartões na proporção 218:162, recortados da campanha acima do texto e sem o escudo da camisa), `assets/institucional` (foto da seção "O esporte não começa no placar", vertical 8:9), `assets/camisetas`, `assets/calcados` e `assets/acessorios` (fotos de uso dos produtos) e `assets/originais` (pranchas originais, não usadas pelo site).
- **Fotos de campanha nos produtos:** cada cor aceita `lifestyle: [{ src, label }]`. Essas fotos entram no fim da galeria, depois das 4 vistas. Hoje existem para: Regata Pro #8 azul-marinho/verde-água, Tênis Elevate azul/verde-água, Bola verde-água, Boné preto e Garrafa preta.

## Próximos passos para produção

- **Banco de dados:** guardar produtos, estoque e pedidos. Hoje os pedidos vão para `server/data/pedidos.jsonl` e o estoque não é baixado.
- **Painel administrativo:** cadastro de produtos e gestão de pedidos.
- **Webhook do Mercado Pago:** validar a assinatura e atualizar o status do pedido. Hoje as notificações só são registradas em `server/data/webhooks.jsonl`.
- **Área do cliente:** login e acompanhamento de pedidos.
