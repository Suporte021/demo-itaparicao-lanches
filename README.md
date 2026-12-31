# Itaparicão Lanches - Sthel

Site demonstrativo de uma página, feito por Kauan Melo para mostrar como ficaria o site do **Itaparicão Lanches - Sthel**, em Morro do Chapéu.

É uma página de demonstração de sucos e lanches de chapa. Mostra fotos do próprio estabelecimento, as informações que deu para confirmar e um botão de contato.

No rodapé aparece o aviso: **Site demonstrativo criado por Kauan Melo**.

O botão de contato abre o Instagram @itaparicao_lanches, porque o telefone publicado muda de uma fonte para outra. Endereço, telefone e horário estão como “a confirmar”.

## O que o cliente ganha

- Ver fotos do lugar e dos pratos antes de ir ou de pedir.
- Falar com a casa por um botão sempre visível.
- Chegar com o link **Como chegar**, que abre o Google Maps.
- Usar o site no celular, no tablet e no computador.

## Para o negócio

- Um endereço próprio na internet, fácil de mandar no WhatsApp e nas redes.
- As informações importantes juntas: fotos, endereço, horário e contato.
- Visual pensado para o celular, que é de onde a maioria das pessoas abre o link.
- Um lugar marcado no código para ligar o pedido online depois, quando o sistema de pedidos estiver pronto.

## Tecnologias

- **HTML**: o texto e a estrutura da página (`index.html`).
- **CSS**: as cores, o fundo com textura e o layout (`css/style.css` e `css/theme.css`).
- **JavaScript**: o menu do celular, as animações ao rolar e o carrossel (`js/main.js`).
- **Hospedagem**: GitHub Pages e Render, como **Static Site** (site estático). Não precisa de servidor nem de banco de dados.

Se você já mexe com Python, pense assim: o HTML é o conteúdo, o CSS é a aparência e o JavaScript é o comportamento. Não há instalação de pacotes.

As fotos são do próprio estabelecimento, encontradas em páginas públicas (Restaurant Guru, guias e redes). Foram convertidas para WebP e carregam só quando aparecem na tela.

## Como ver no computador

1. Abra a pasta do site.
2. Dê dois cliques em `index.html`. Ele abre no navegador.

Ou, no terminal, dentro da pasta:

```bash
python3 -m http.server 8000
```

Depois abra http://localhost:8000

## Como editar

- Textos, telefone e endereço: `index.html`.
- Cores: o começo de `css/theme.css`, nas variáveis que começam com `--`.
- Fotos: pasta `img/`. Troque o arquivo mantendo o mesmo nome, por exemplo `hero.webp`.
- Botão de pedido: procure o comentário `PEDIDO ONLINE` no `index.html`. Os botões com a classe `js-pedido` são os que devem receber o link do pedido online quando ele existir.

## Publicar de novo

O site é publicado em dois lugares:

- GitHub Pages, a partir da raiz da branch `main`: https://suporte021.github.io/demo-itaparicao-lanches/
- Render, como Static Site, ligado à branch `main`: https://demo-itaparicao-lanches.onrender.com/

Quando os arquivos da `main` mudam, os dois publicam a versão nova sozinhos.

Configuração do Render:

- Build command: `echo site pronto`
- Publish directory: `.`
