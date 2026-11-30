# Portal PS4 Games

**Aluno:** Enzo Camelo de Oliveira
**Turma:** 166 **Curso:** Técnico em Desenvolvimento de Sistemas (TDS) · **Instituição:** IFPI - Campus Teresina Central
**Disciplina:** Internet e Aplicações Web **Trabalho final:** Projeto 6 – Portal de games

**Site publicado:** https://nz-png.github.io/trabalho-final-html-css/

## Descrição

Portal dedicado aos jogos mais famosos do PlayStation 4, feito exclusivamente com HTML e CSS (sem JavaScript, frameworks, Flexbox, Grid ou media queries). Reúne dez jogos (GTA V, Red Dead Redemption 2, Call of Duty: Modern Warfare, Resident Evil 2, Mortal Kombat 11, Gran Turismo Sport, The Witcher 3, Final Fantasy VII Remake, FIFA 23 e F1 2021), rankings, comparativos técnicos, glossário e referências.

## Páginas

| Página | Arquivo | Conteúdo |
|---|---|---|
| Início | `index.html` | Apresentação e jogos em destaque, com links para as fichas |
| Jogos | `jogos.html` | Fichas descritivas de dez jogos e lista aninhada por plataforma e gênero |
| Rankings | `rankings.html` | Top 10 em lista invertida, pódios, linha do tempo e tabela de notas |
| Comparativos | `comparativos.html` | Tabela de plataformas, requisitos mínimos e recomendados e ficha do PS4 |
| Sobre | `sobre.html` | Sobre o projeto, glossário (FPS, RPG, DLC, NPC e outros) e referências |

## Estrutura de arquivos

```
trabalho-final-html-css/
  index.html
  jogos.html
  rankings.html
  comparativos.html
  sobre.html
  estilos.css                 (tema principal, escuro, ativo no site publicado)
  estilos-alternativos.css    (tema alternativo, claro, só no repositório)
  README.md
  imagens/
```

### Como testar o tema alternativo

Em qualquer página, troque `href="estilos.css"` por `href="estilos-alternativos.css"`. O HTML não muda: apenas a folha de estilos.

## Uso de inteligência artificial

**Ferramenta utilizada:** Claude (Anthropic).

**Situações em que a IA ajudou:**

1. Planejamento da estrutura das cinco páginas e da navegação (horizontal, vertical e combinada).
2. Geração do código HTML e CSS, incluindo as duas folhas de estilo com a mesma estrutura e paletas diferentes.
3. Criação das tabelas com `colspan`, `rowspan`, linhas zebradas e imagens em células.
4. Elaboração de textos e glossário, que foram revisados pelo aluno.
5. Criação das ilustrações iniciais, do favicon e dos fundos.

**Situação em que o aluno corrigiu ou adaptou uma sugestão da IA:**

Mudança e troca de imagens por imagens reais, substituição em formatação e temática de cor do site, e verificação de links externos, além de atribuição de opinião pessoal.

## Referências

- Textos: escritos pelo aluno a partir das páginas oficiais dos jogos e de https://www.playstation.com e https://pt.wikipedia.org/wiki/PlayStation_4.
- Requisitos de PC: páginas dos jogos na Steam (https://store.steampowered.com).
- Capas dos jogos: Material de divulgação das publicadoras (Rockstar Games, Activision, Capcom, Warner Bros., Sony, CD Projekt, Square Enix e Electronic Arts), usado apenas em trabalho escolar.
- Logotipo, favicon, fundos, controle e animação: criados com ferramentas de IA e código.
- Fontes: Google Fonts (Orbitron e Roboto no tema principal; Rajdhani e Nunito no alternativo).
