# Trampolim

Eletrodomésticos, eletrônicos, serviços e oportunidades de trampo para quem compra, vende ou procura trabalho no Brasil.

🌐 **Site:** [https://trampolim.vercel.app/](https://trampolim.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Trampolim](https://github.com/JorgeRamalho/Trampolim)

## Sobre

O Trampolim junta a loja de eletrodomésticos e eletrônicos a um radar de anúncios de trabalho, serviços e produtos novos, semi-novos e usados. A busca filtra por estado, preço, condição e plataforma cadastrada (loja Trampolim, Mercado Livre, OLX, Meta Marketplace e Yahoo Shopping), e a compra segue no carrinho com Pix, cartão ou Mercado Pago.

## Funcionalidades

- Busca de produtos, serviços e trampo, com filtro por estado, tipo, condição e faixa de preço
- Radar de anúncios das plataformas cadastradas: loja Trampolim, Mercado Livre, OLX, Meta Marketplace e Yahoo Shopping
- Vitrine por categorias de eletrodomésticos e eletrônicos, com ofertas e carrossel de destaques
- Carrinho, finalização da compra com Pix, cartão e Mercado Pago, e rastreio de pedido
- Conta com cadastro e login, favoritos, meus anúncios e conversas das negociações
- Instalação como aplicativo (PWA), com QR Code para adicionar à tela inicial

## Tecnologias

- HTML, CSS e JavaScript
- React 19 e Vite
- Node.js e Express
- Autenticação com JWT
- SQLite e PostgreSQL
- Mercado Pago
- PWA (manifesto e service worker)

## Como executar

É preciso ter o Node.js 18 ou superior.

```bash
git clone https://github.com/JorgeRamalho/Trampolim.git
cd Trampolim
npm install
npm run install:all
npm run dev
```

O site principal abre em `http://localhost:4000`. O aplicativo React abre em `http://localhost:3000` e encaminha as chamadas `/api` para a porta 4000.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Site principal |
| `css/` e `js/` | Estilos e comportamento do site |
| `react/` | Aplicativo em React e Vite |
| `backend/` | API em Express |
| `assets/` | Logo, imagens e ícones |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
