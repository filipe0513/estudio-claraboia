# Estúdio Claraboia — site

Site de apresentação do Estúdio Claraboia, escritório de arquitetura, interiores e design em Recife - PE.

Página única: ao rolar, um feixe de luz entra pela claraboia e atravessa o dia, mostrando o estúdio, os serviços, dois projetos e o contato.

## Estrutura

```
index.html   página única (HTML, CSS e JS no mesmo arquivo)
fonts/       Satoshi Variable
img/         logos, grafismo e fotos dos projetos
```

É um site estático, sem build e sem dependências.

- **Identidade visual:** cores e fonte no bloco `:root` no topo do `index.html`.
- **Projetos:** lista `PROJETOS` no script do `index.html`; as fotos ficam em `img/`.
- **Contato:** WhatsApp, e-mail e Instagram estão na seção `#contato` e nos botões "Entre em contato".

## Rodar localmente

Abra o `index.html` no navegador, ou sirva a pasta:

```
python3 -m http.server 8000
```

## Publicar no Cloudflare Pages

1. Cloudflare > Workers & Pages > Create > Pages > Connect to Git.
2. Escolha este repositório e a branch `main`.
3. Framework preset: **None**. Build command: vazio. Build output directory: `/` (raiz).
4. Salve e publique. Cada push na `main` publica de novo.

O domínio `estudioclaraboia.com` (registrado na GoDaddy) entra depois, em Custom domains do projeto no Pages.

## Pendências

- Parágrafo sobre a Gabi e texto final dos serviços.
- Portfólio completo (a estrutura já está pronta na lista `PROJETOS`).
