# Kit de Sobrevivência do Jovem Adulto

Site estático de estudo com dicas práticas para a vida adulta, organizado em quatro categorias: culinária, manutenção, lavanderia e burocracia.

## O que foi praticado

- Site com várias páginas interligadas por navegação (menu no cabeçalho e cards na página inicial)
- Alternância entre tema claro e escuro, com a preferência salva no navegador (localStorage)
- Menu mobile (hambúrguer) com JavaScript
- Layout responsivo com CSS e ícones da biblioteca Lucide

## Páginas

- `index.html` — página inicial, com apresentação do projeto e cards das categorias
- `culinaria.html` — Culinária de Sobrevivência
- `manutencao.html` — Manutenção Básica
- `lavanderia.html` — Lavanderia Descomplicada
- `burocracia.html` — Burocracia Traduzida

## Tecnologias

- HTML
- CSS
- JavaScript
- Google Fonts (Inter)
- Lucide (ícones)

## Estrutura

- `index.html`, `culinaria.html`, `manutencao.html`, `lavanderia.html`, `burocracia.html` — páginas do site
- `style.css` — estilos (inclui o tema escuro)
- `script.js` — alternância de tema e menu mobile
- `fogueira.png` — favicon do site

## Como rodar localmente

Basta abrir o arquivo `index.html` no navegador. Como o site carrega fontes e ícones de CDNs externas (Google Fonts e Lucide), é ideal estar conectado à internet.

Também é possível servir a pasta com um servidor simples:

```bash
python3 -m http.server 8000
```

E acessar `http://localhost:8000`.
