# Benga Store

Loja online para venda de roupas, peças de fardo, roupas usadas, ténis e acessórios em Luanda.

## Stack
- Vite + JavaScript
- Interface responsiva em português
- Catálogo, pesquisa e filtros
- Carrinho e checkout sem pagamento online
- Painel inicial para gerir produtos e encomendas

## Desenvolvimento
```bash
npm install
npm run dev
```

## Importante antes de publicar
Esta primeira versão é um protótipo funcional de interface. Os dados de produtos e encomendas ficam em `localStorage` no navegador atual. Isso **não** é adequado para uma loja real com vários clientes/dispositivos, nem fornece autenticação administrativa segura.

Próxima etapa obrigatória: ligar uma base de dados e autenticação (por exemplo, Supabase), criar políticas de acesso para administrador/cliente, persistir encomendas e stock no servidor, e só então publicar para receber pedidos reais.

O checkout não processa pagamentos online. O cliente escolhe pagamento exclusivamente na entrega; o administrador regista manualmente o recebimento depois da entrega.
