<div align="center">

# RetroZone 2000 · Loja fictícia de games retrô

**Site temático de uma loja de jogos de PS2 e GameCube, com visual neon cyberpunk, catálogo, página de jogo e carrossel feito só com CSS.**

[![Demo ao vivo](https://img.shields.io/badge/demo-ao%20vivo-FF00FF?style=flat-square)](https://betobelch.github.io/retrozone-2000/)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](LICENSE)

🇧🇷 Português · [🇺🇸 English](README.en.md)

</div>

![Página inicial da RetroZone 2000: logo em neon ciano, título verde "Reviva a era de ouro dos videogames" e botão Explorar Jogos](docs/inicio.png)

> Projeto de estudo (2025). A loja é fictícia.

## O problema

Colecionadores de jogos antigos procuram mais do que um preço: querem reviver a estética da época. Uma loja de games
retrô com cara de e-commerce genérico não conversa com esse público. O desafio era criar uma identidade visual forte e
coerente em várias páginas usando só HTML e CSS.

## A solução

Um site de seis páginas com tema neon dos anos 2000:

- **Início** com chamada principal e jogos em destaque.
- **Jogos:** catálogo de PS2 e GameCube com plataforma e nota, além de um **carrossel de destaques feito só com CSS** (botões de rádio e `label`, sem JavaScript).
- **Página de jogo** com capa, plataforma, nota, ano, gênero, descrição e imagens extras.
- **Consoles:** PlayStation 2 e GameCube com logos e fotos.
- **Contato** e **Notícias**, com newsletter.
- **Layout responsivo** (o menu se reorganiza abaixo de 768 px).
- **Efeitos neon** com `text-shadow`, `box-shadow` e animações de brilho e *glitch* em CSS.

| | |
|---|---|
| ![Catálogo de jogos com busca, filtros e carrossel de destaques](docs/jogos.png) | ![Página do jogo Kirby Air Ride com capa, nota, ano e gênero](docs/pagina-jogo.png) |

## Tecnologias

HTML e CSS puros, com uma folha de estilo base (`style.css`) e uma por página em `src/style/base/`. Fontes do
sistema com aparência retrô e animações com `@keyframes`. Sem JavaScript, frameworks nem build.

## Resultado

- **Demo no ar** em [betobelch.github.io/retrozone-2000](https://betobelch.github.io/retrozone-2000/).
- **Imagens e links funcionando no GitHub Pages:** a página inicial usava caminhos `../src/...`, que no Pages saem da pasta do projeto e quebravam as imagens e os links dos destaques. Os 12 jogos do catálogo usavam um serviço de placeholder que saiu do ar; agora têm capas SVG próprias, no mesmo estilo neon.
- **Uma página inicial só:** havia uma cópia de `index.html` dentro de `src/` que podia ficar desatualizada; as páginas internas agora voltam para a raiz.
- **Textos alternativos corrigidos** nas imagens (alguns descreviam jogos que não eram os da foto).

## Próximos passos

- Busca e filtros por plataforma no catálogo (hoje são apenas visuais) com JavaScript.
- Completar as páginas de Notícias e Contato.
- Página própria para cada jogo (hoje a página de jogo é um modelo único).

## Como rodar

Abra `index.html` no navegador. Não há dependências.

## Estrutura

```
index.html              página inicial
src/
  pages/                jogos, página de jogo, consoles, notícias e contato
  style/style.css       estilo base e tema neon
  style/base/           estilos de cada página
  img/                  consoles, logos, discos e capas (capas/)
docs/                   capturas de tela
```

## Licença

Código sob a [licença MIT](LICENSE). Os nomes, logos e imagens de jogos e consoles pertencem às suas respectivas
empresas (Sony, Nintendo e outras) e aparecem aqui apenas para fins de estudo.

---

<div align="center">

Feito por **Roberto Belchior** · [Bit & Traço](https://any.bittracos.workers.dev)

</div>
