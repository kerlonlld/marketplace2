# Marketplace — Projeto de estudo

Protótipo estático de catálogo, filtros, detalhes de produto e carrinho.

- **Demonstração publicada:** https://kerlonlld.github.io/marketplace2/
- **Tecnologias:** HTML, CSS e JavaScript.

## Executar localmente

Como o projeto usa arquivos estáticos, sirva a pasta raiz com qualquer servidor HTTP. Por exemplo:

```sh
python -m http.server 8000
```

Abra `http://localhost:8000/`. O checkout é uma demonstração de interface; o projeto não possui API de pedidos nem integração com gateway de pagamento.

## Limites e segurança

O cadastro/login compara dados armazenados em `localStorage`, incluindo a senha em texto simples. Não é autenticação segura. Os ícones de login social são apenas elementos visuais e não conectam a provedores. Não use senhas, e-mails ou dados pessoais reais; esse protótipo não deve ser usado como loja ou serviço de contas em produção.
