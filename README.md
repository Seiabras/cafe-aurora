# Café Aurora

> **In English:** a fictional cyberpunk café "hidden between dimensions", built for the Interface Development course
> (CEUB, 2026/2). The same prompt went to three AIs (ChatGPT, Gemini and DeepSeek); I picked the best result, studied it
> and rebuilt the code step by step. It comes in five builds (plain CSS, Bootstrap, Tailwind, Bulma and Pico), in 13
> languages, and turns into a bakery by day. Live: https://cafe.linupedia.com.br

Site de uma cafeteria fictícia, cyberpunk, “escondida entre dimensões”. Fiz para a disciplina de Desenvolvimento de
Interfaces (CEUB, 2026/2), na atividade em que o mesmo prompt foi usado em três IAs (ChatGPT, Gemini e DeepSeek) para
gerar páginas com HTML, CSS e JavaScript. Escolhi a versão do DeepSeek como a melhor, estudei e reconstruí o código
passo a passo, e hoje ele é o site de exemplo do simulador do [Linu Sites](https://sites.linupedia.com.br/#exemplo).

**No ar:** https://cafe.linupedia.com.br

## Versões

| Versão | Endereço | O que muda |
|---|---|---|
| CSS puro | [`/`](https://cafe.linupedia.com.br/) (`index.html`, `estilo.css`, `script.js`) | Todo o layout e o tema escritos à mão; é a versão que aparece no simulador do Linu Sites |
| Bootstrap 5.3 | [`/bootstrap/`](https://cafe.linupedia.com.br/bootstrap/) | O grid, a navbar e os utilitários vêm do Bootstrap (em `bootstrap/vendor/`); o tema neon sobrescreve os componentes |
| Tailwind CSS 3.4 | [`/tailwind/`](https://cafe.linupedia.com.br/tailwind/) | O layout vira classes utilitárias no HTML, compiladas em `tailwind/tailwind.css`; o CSS próprio fica com o tema e as animações |
| Bulma 1.0 | [`/bulma/`](https://cafe.linupedia.com.br/bulma/) | Colunas e componentes prontos como no Bootstrap, mas só CSS, sem script; a compilação com prefixo `bulma-` e sem utilitários (em `bulma/vendor/`) para não brigar com o tema |
| Pico CSS 2 | [`/pico/`](https://cafe.linupedia.com.br/pico/) | Quase sem classes: estiliza as próprias tags (`nav`, `button`, `input`, `article`); o HTML fica o mais limpo dos cinco, e o trabalho é desfazer o que ele faz sozinho (em `pico/vendor/`) |

As cinco têm o mesmo conteúdo: tela de abertura, cursor próprio, fundo de partículas em canvas, seções que aparecem ao
rolar, cardápio, um “laboratório” para montar a bebida (a xícara é desenhada só com CSS) e um painel que desloca o
matiz de todas as cores.

## Idiomas

O site está em 13 idiomas (cada parte nova nasce em pt-BR e entra nas outras numa leva só): português do Brasil na raiz e `/pt-pt/`, `/es/`, `/ca/`, `/nl/`, `/en/`, `/fr/`, `/de/`,
`/it/`, `/intl/` (inglês internacional), `/ja/`, `/ko/` e `/zh-hant/`, com as alternativas
de cada página para os buscadores; o simulador de cada idioma do Linu Sites abre o Café no mesmo idioma. As páginas de cada idioma são geradas no repositório do
Linu Sites, `Seiabras/linu-sites` (privado desde 29/11/2026), onde o modelo e os textos ficam em `ferramentas/cafe/`; aqui ficam as
páginas prontas. As frases que o script escreve vão num `<script type="application/json">` em cada página.

Desde 1/11/2026, as versões `/bootstrap/` e `/tailwind/` também estão nos 13 idiomas (`/<idioma>/bootstrap/`,
`/<idioma>/tailwind/`), e a Bulma e a Pico também (`/<idioma>/bulma/`, `/<idioma>/pico/`): 65 páginas no total. Só a
`versoes.html` fica em português, porque é da disciplina.

## Trocar de versão e entender o que muda (1/11/2026)

O rodapé de cada versão tem a mesma lista (CSS puro · Bootstrap · Tailwind · Bulma · Pico · comparar as cinco), que
leva de qualquer uma para qualquer outra, com a atual marcada. A página [`versoes.html`](versoes.html), só em
português, explica o que muda quando entra um framework: a ideia de cada um, quem faz o layout, como fica o HTML, o
tema, o JavaScript, o peso e o que quebrou de verdade ao trocar. O peso do código comprimido (CSS e scripts, sem fontes
nem imagens): CSS puro 40 KB, Bootstrap 83 KB, Tailwind 30 KB, Bulma 63 KB e Pico 41 KB.

## De dia, a Padaria Aurora

Das 6h às 18h no relógio de quem visita, o Café vira a Padaria Aurora: o mesmo universo da fenda, só que de manhã
(croissant de 2087 camadas, pão de gravidade zero). Mudam as cores (creme, trigo, casca), o fundo (farinha no ar em vez
da grade de neon), o letreiro, o cardápio, os depoimentos, o horário, e o laboratório vira “Monte o seu pão”: a
farinha, o tempo de forno (a casca doura e o pão cresce) e o que vai por cima.

- O `inicio.js` escolhe o modo antes de pintar (`data-modo` no `<html>`): primeiro `?modo=dia` ou `?modo=noite` no
  endereço, depois a escolha guardada pelo botão de sol e lua, depois o relógio. Sem JavaScript, fica o café.
- Cada texto que muda está duas vezes no HTML (`.so-noite` e `.so-dia`) e o CSS esconde o do outro modo. As cores de
  dia são as mesmas variáveis redefinidas no bloco 17 do `estilo.css`. De noite o painel gira o matiz; de dia ele muda
  a luz da hora (ver “A luz da padaria” abaixo).
- O botão faz a virada: o neon pisca, a tela se cobre, o sol nasce (ou a lua desce) e o modo troca por baixo. Com
  “menos movimento”, troca direto.

Para abrir direto a padaria: https://cafe.linupedia.com.br/?modo=dia

## Um café “de verdade” (1/11/2026)

Só na versão em CSS puro (as outras duas ficam como a página original, para comparar o jeito de fazer):

| O quê | Como funciona |
|---|---|
| Pedido | “+ Pedido” em cada item do cardápio e “Adicionar ao pedido” no laboratório; o “Pedir agora” abre o pedido, com quantidades, total, nome (validado na hora), comer aqui ou levar, hora e observação. “Mandar no WhatsApp” abre a mensagem pronta. O Café é fictício: o WhatsApp abre sem número, para a pessoa escolher o contato. |
| Cardápio | Filtros (de noite: quente, gelado, doce, intenso, sem lactose, sem cafeína; de dia: doce, salgado, saindo do forno, sem lactose, sem glúten) e “Detalhes” em cada item (temperatura, cafeína, calorias, alérgenos). |
| Teste | “Que bebida combina com você?” (de dia, “que pão”): três perguntas e o item do cardápio que mais combina, com o botão de pedir. |
| Reservas | Nome, pessoas, dia e hora, com erro ao lado do campo; a hora respeita o horário (o café fecha das 4h às 6h; a padaria abre das 6h às 18h). As reservas ficam listadas, com “Confirmar no WhatsApp” e “Cancelar”. |
| Cartão de carimbos | Cada pedido mandado vale um carimbo; com dez, “o próximo é por conta da casa”. |
| Sem internet | `sw.js` e `manifest.webmanifest`: a página principal e o que ela usa ficam guardados; os outros idiomas e versões, quando a pessoa os abre. |

O que a pessoa faz fica no `localStorage` do navegador. Embutido no simulador do Linu Sites, nada disso aparece: o
simulador só mostra as partes que estão na tabela de preços dele.

Lighthouse no celular (1/11/2026, servidor local, sem compressão): a página principal com 93 de desempenho e 100 em
acessibilidade, boas práticas e SEO; a `versoes.html` com 99 e 100. O axe 4.10 não acha falha de dia nem de noite, em
390 e 1280 px.

## Café e padaria com as mesmas partes (1/11/2026)

Tudo o que o café tem, a padaria tem, e vice-versa: os quatro detalhes de cada item, seis filtros (de dia: doce, salgado,
saindo do forno, sem lactose, sem glúten e vegano), o teste, o pedido e as reservas. As versões com framework
também viram padaria de dia, com o botão de sol e lua, o pão do “Monte o seu pão” e a farinha no ar, pelos arquivos
`padaria.css` e `padaria.js`, que as quatro usam. No simulador do Linu Sites, o pedido, o cardápio com filtros, o teste,
as reservas e o cartão de carimbos são módulos com preço, que ligam e desligam ali.

## Os modificadores aparecem na xícara (1/11/2026)

No “Monte sua bebida”, cada modificador muda a xícara, como as coberturas mudam o pão de dia: a Poeira de Cometa cai do
alto em brilhos, a Espuma de Plasma faz uma espuma rosa que pulsa, o Cristal de Açúcar boia na bebida e a Flor de Neon
gira sobre a espuma. O script põe `com-1` a `com-4` na `.cup-wrap`; nas versões com framework, quem faz isso é o
`padaria.js`. Com “menos movimento”, aparecem parados.

## A abertura (1/11/2026)

A tela de abertura (“Calibrando moagem quântica…”, de dia “Acendendo o forno…”) é a exceção “abertura de identidade”
das diretrizes de UX do Linu Sites: aparece só na primeira página da sessão (`sessionStorage`, classe `ja-abriu` posta
pelo `inicio.js`), dura 0,9 s (até 1,4 s; eram 3 s até 4/11/2026, quando o Café ficou lento demais), some com um toque em qualquer lugar, no botão “Pular abertura” ou com Esc, Enter ou
espaço, e fica parada com “menos movimento”. Vale nas cinco versões. Embutido no simulador do Linu Sites, ela só
aparece quando alguém liga o módulo “Abertura de identidade” ou toca em “Ver a abertura”, com a duração escolhida ali
(1,5 ou 3 s).

### Quanto a abertura custa (medido em 2/11/2026)

Celular de 390 px, mediana de três medidas. O Lighthouse não serve para isso: ele conta o logo da abertura como o
“maior conteúdo” e dá praticamente a mesma nota às três (desempenho 95, 94 e 94; acessibilidade e boas práticas 100).
O que conta é quando a pessoa começa a ver o Café de verdade:

| Abertura | 4G lento (o do Lighthouse) | 4G bom |
|---|---|---|
| Sem abertura | 1,6 s | 0,6 s |
| 1,5 s | 2,3 s | 1,7 s |
| 3 s (a de hoje) | 3,2 s | 3,1 s |

No 4G lento, os 3 s custam 1,6 s a mais que nada; no 4G bom, 2,5 s a mais. É por isso que site de cliente fica com
1,5 s nas diretrizes; aqui, num trabalho em que a abertura faz parte da experiência, ficaram os 3 s.

## Um lugar, dois turnos (4/11/2026)

O Café e a Padaria são o mesmo estabelecimento: a padaria abre das 6h às 18h, e o café das 18h às 6h. Às 18h o forno
esfria e a fenda reabre; às 6h ela encolhe até virar forno. No alto da página, nos dois modos, um relógio diz o que
está aberto agora pelo relógio de quem visita e quanto falta para a troca de turno (`inicio.js`). Os horários, as
reservas e a história da Origem seguem os turnos. Nas 13 línguas desde 26/11/2026, com a hora no jeito de cada uma.

## Fotos e desempenho (4/11/2026)

As fotos do cardápio (6 bebidas e 6 pães), da fachada atrás do título e do balcão na Origem foram feitas com a API de
imagens do Google, sempre em par: de noite, o café; de dia, a padaria, no mesmo lugar (a de dia nasceu com a de noite
como referência). Cada uma tem de 12 a 94 KB em WebP, em dois tamanhos, e a do modo que não está à vista não é
baixada. Os pedidos e a escolha de cada foto ficam no `linu-sites` (`ferramentas/cafe/arte/`).

No mesmo dia o Café ficou mais leve, medido como um celular simples (processador 4× mais lento): o título passou a
aparecer em 1,5 a 1,7 s (eram 3,9 s); as entradas ao rolar, em 0,4 s; o fundo só anda com a abertura à vista (20
quadros por segundo no celular), e o que gira ou pulsa fora da tela fica parado. Com a tela parada, o processador
caiu de 34% para 19% no topo e uns 3% depois de rolar.

## Projeto final: login, busca, carrossel e painel de acessibilidade (18/11/2026)

Para o projeto final da disciplina, a versão principal (CSS puro) ganhou cinco partes, nas 13 línguas desde 26/11/2026. Cada
uma existe no café e na padaria e tem arrumação própria no celular, no tablet e no computador.

| Parte | Arquivos | O que faz |
|---|---|---|
| Painel de acessibilidade | `recursos.js`, `recursos.css`, `inicio.js` | Botão fixo “Acessibilidade” que abre uma janela com: tema escuro (café) ou claro (padaria), tamanho do texto (90% a 150%), alto contraste, links sublinhados, fonte simples, mais espaço entre linhas e animações paradas. As escolhas ficam no `localStorage` (`aurora-acessibilidade`) e o `inicio.js` aplica antes de pintar. |
| Busca no cardápio | `recursos.js`, `recursos.css` | Campo de busca (`role="search"`) que procura no nome e na descrição, sem diferenciar acentos, e soma com os filtros que já existiam. O resultado é anunciado ao leitor de tela (`aria-live`). |
| Galeria de fotos | `recursos.js`, `recursos.css` | No fim da seção Origem, um carrossel com as fotos da casa (a rua, o balcão e dois itens do cardápio), as do café de noite e as da padaria de dia, com texto alternativo e legenda. Usa o mesmo carrossel dos depoimentos. |
| Carrossel dos depoimentos | `recursos.js`, `recursos.css` | As Transmissões (de dia, Recados) viram um carrossel com setas, bolinhas, arrastar com o dedo e setas do teclado. Passa sozinho a cada 7 s, mas para com o botão de pausa, com o mouse em cima, com o foco dentro, com “menos movimento” no sistema ou com “Parar animações” (WCAG 2.2.2). |
| Login | `entrar.html`, `entrar.js` | Página com abas “Entrar” e “Criar conta”, erros em cada campo, mostrar ou esconder a senha e “continuar conectado”. O Café é fictício: a conta fica só no navegador e, da senha, só o resumo SHA-256. O menu mostra “Entrar” ou “Olá, nome”. |

| | Celular | Tablet | Computador |
|---|---|---|---|
| Acessibilidade | só o ícone, acima da barra “Pedir”; a janela sobe de baixo | ícone e nome; a janela abre no meio | ícone e nome; a janela vira uma gaveta à esquerda |
| Busca | acima dos filtros, largura toda | acima dos filtros | numa coluna à esquerda dos filtros |
| Carrosséis (fotos e depoimentos) | um slide por vez; setas embaixo | o atual no meio, pontas dos vizinhos à vista | setas nas laterais, depoimento maior |
| Login | só o formulário | só o formulário, mais folgado | o formulário ao lado do que a conta guarda |

Conferido em 18/11/2026 com o `conferir-visual.mjs` (axe 4.10, Playwright) em 390, 820 e 1280 px, no claro e no escuro,
na página inicial e no login: nenhuma falha séria ou crítica, nenhum erro no console, nada rolando de lado.

## Depuração, idiomas e o painel com cara de terminal (26/11/2026)

Na versão principal, nas 13 línguas, o painel de acessibilidade ganhou três coisas:

| Parte | Arquivos | O que faz |
|---|---|---|
| Depuração | `depurar.js`, `recursos.css` (bloco 6) | “Ligar a depuração” no painel. Depois, tocar ou clicar em qualquer parte da tela mostra como ela foi feita: o que é e em que arquivos está (a lista `dep_partes` do bloco `#textos-cafe`, com 45 partes; o que não está na lista usa a explicação da parte que o contém), o caminho até ela (cada degrau leva ao pai), a caixa, o estilo calculado, as regras do CSS que pegam nela, na ordem do navegador, e o HTML. Enquanto está ligada, o clique só inspeciona (não abre link, não envia formulário). No teclado: Tab até a parte e Enter. Esc ou “Sair” desliga. O `depurar.js` só é baixado na primeira vez que alguém liga. |
| Idiomas | `recursos.js` | As 13 línguas, cada uma com o próprio nome, no primeiro grupo do painel. Os endereços vêm dos `<link rel="alternate" hreflang>` da página, então levam à mesma versão no outro idioma. No menu, um atalho com o código do idioma de agora (“◍ PT”) abre o painel já nessa lista. |
| Visual de terminal | `recursos.js`, `recursos.css` (bloco 5) | O painel virou um “módulo do sistema” da fenda (de dia, do forno): linhas de tela no fundo, cantos em colchete, o título com o brilho partido em ciano e magenta e uma falha rápida ao abrir, grupos numerados, teclas com cantos cortados, chaves com luz e um medidor do tamanho do texto. A decoração é `aria-hidden` ou CSS; o que o leitor de tela lê não mudou. |

| | Celular | Tablet | Computador |
|---|---|---|---|
| Inspetor | sobe de baixo, até 58% da tela | cartão no canto de baixo, à direita | gaveta à direita, da altura da tela |
| Idiomas no painel | dois por linha, mais justos | três por linha | dois por linha (a gaveta tem 400 px) |

Conferido em 26/11/2026 com Playwright em 390, 820 e 1280 px, de dia e de noite: a depuração liga, inspeciona e
desliga com Esc, os 13 idiomas aparecem com o atual marcado, nada rola de lado e o console fica sem erros.

## A luz da padaria (26/11/2026)

De noite, o “Sintonizar dimensão” gira o matiz de tudo em até ±70°: é neon de outra dimensão, e combina. De dia isso
não fazia sentido: a casca (matiz 24) virava verde ou rosa-choque e as fotos dos pães ficavam esquisitas. Então, de
dia, o mesmo controle vira **“Sintonizar a luz”**, a hora do sol no turno da padaria:

| Ponta | Hora | O que muda |
|---|---|---|
| Esquerda | 6h, amanhecer | fundo rosado, cores de destaque puxando para o rosa e um pouco mais claras, fotos levemente mais frias e claras |
| Meio | 12h, meio-dia | as cores de sempre |
| Direita | 18h, fim de tarde | fundo dourado, cores mais quentes, saturadas e escuras, fotos com sépia e mais saturação |

- O desvio fica pequeno (matiz de −14° a +6°), então pão continua com cor de pão; as fotos ganham sépia, saturação e
  brilho em vez de girar o matiz. A trilha do controle é o próprio dia (rosa, claro, dourado) e o rótulo diz a hora
  (“9h30 · manhã”), também para o leitor de tela (`aria-valuetext`).
- De dia, o controle começa na hora de agora. Cada modo guarda o seu valor: a dimensão da noite fica como estava quando
  a padaria abre, e volta quando o café reabre.
- Quem faz é o `inicio.js` (as variáveis `--luz-*`), que as cinco versões carregam; o CSS está no bloco 17 do
  `estilo.css` e no `padaria.css`.
- Um botão abaixo do controle volta: de dia, “↺ Agora” (a hora de verdade); de noite, “↺ Origem” (0°). Fica
  desligado quando o controle já está lá.
- Conferido com o axe 4.10 em 26/11/2026 (ver abaixo). Na primeira passada, a versão Bootstrap às 18h tinha texto
  laranja a 4,48:1 sobre as seções douradas: as cores dela (`--aurora-*`, no `padaria.css`) só seguiam o matiz da luz,
  não a claridade. Agora seguem, e o fim de tarde escurece as cores de destaque um pouco mais.

## Conferência de acessibilidade (26/11/2026)

Com o `conferir-visual.mjs` (axe 4.10, Playwright) do linuarquivos: a página inicial, o login, as quatro versões com
framework e a inglesa, em 390, 820 e 1280 px, claro e escuro, sem falha séria ou crítica, sem erro no console e sem
rolagem lateral. Como o painel, a depuração e a luz só aparecem depois de um clique, uma segunda passada abriu cada
um antes do axe: o painel aberto, a barra e o inspetor da depuração (com todas as seções abertas), e a luz às 6h e
às 18h nas cinco versões, de dia e de noite, nas três larguras: 54 conferências, nenhuma falha.

## As 13 línguas, a troca de idioma no rodapé e o celular (26/11/2026)

Com o pt-BR aprovado, a leva da regra 8 levou às outras 12 línguas tudo o que tinha nascido só em português: o painel
de acessibilidade, a busca, os carrosséis e a galeria, a depuração (com as 45 explicações), a luz da padaria, o relógio
de turno e o que mudou em 04/11 (horários, “das 18h às 6h”, a Origem, os botões de modo, as mensagens da reserva).
O login também: o `entrar.html` existe em cada idioma (`/<pasta>/entrar.html`). A hora sai no jeito de cada língua
(“18h05”, “18:05”, “6:05 p.m.”, “18時”).

As cinco versões ganharam no rodapé, abaixo da troca de versão, as 13 línguas com o próprio nome, levando à mesma
versão no outro idioma. As versões com framework não tinham o painel nem outro jeito de trocar de língua.

Conferido em celulares emulados com toque (iPhone 13 e Pixel 7): a depuração no toque só inspeciona (o “+ Pedido” não
entra no pedido), a página continua rolando e a parte escolhida fica à vista acima do inspetor, que sobe de baixo.
Duas coisas só no aparelho de verdade: o deslizar do dedo com a depuração ligada e o tamanho do texto do inspetor.

O inspetor e o seletor de idiomas também existem genéricos, para outros sites, em
`linuarquivos/modelos/ferramentas/depuracao/`.

## O item escolhido em destaque e o botão “Efeitos visuais” (3/12/2026)

No cardápio, nas cinco versões e nos dois modos, o cartão escolhido (ponteiro em cima, foco do teclado ou toque) sobe,
cresce 5%, ganha borda cheia e brilho na cor dele (de dia, marrom-dourado), e os outros recuam: ficam menores, mais
apagados e com menos cor. O `scale` e o `translate` são propriedades à parte do `transform`, então somam com a
inclinação do `script.js`. Com “menos movimento” ou “Parar animações”, nada cresce nem sobe; o brilho fica.

O interruptor **“Efeitos visuais”** liga e desliga isso tudo (o destaque, a inclinação, a luz que segue o ponteiro e o
zoom da foto). Abre **ligado**; desligado, o `<html>` ganha `.sem-efeitos` e a escolha fica no navegador
(`aurora-efeitos`), aplicada pelo `inicio.js` antes de pintar. Fica ao lado do teste na versão principal e logo acima
dos cartões nas outras. Por enquanto só em pt-BR (a chave `ux.efeitos`): nas outras línguas o botão não aparece e os
efeitos ficam sempre ligados, até a tradução entrar numa leva só.

| Parte | Arquivos |
|---|---|
| Destaque e `.sem-efeitos` | `recursos.css` (bloco 7, versão principal) e `padaria.css` (as outras quatro) |
| Interruptor | `inicio.js` (o mesmo nas cinco versões) |

Conferido em 3/12/2026 com Playwright em 390, 820 e 1280 px, de dia e de noite, no CSS puro, no Bootstrap e no Pico:
o botão abre ligado, desliga ao toque e o console fica sem erros.

## Segurança

O site segue a mesma política de segurança dos sites do Linu Sites: tudo vem do próprio endereço, sem CDN, sem fonte
do Google e sem estilo ou script dentro do HTML. Por isso as fontes (Orbitron e Rajdhani, licença OFL em
`fontes/OFL.txt`), o Bootstrap, a Bulma e a Pico (licença MIT, cada uma no seu `vendor/`) ficam aqui dentro, e o Tailwind vai compilado.

Dentro do simulador, a página do Linu Sites liga e desliga partes do Café por `postMessage`; o Café só aceita essas
mensagens de `https://sites.linupedia.com.br`.

## Como abrir

Pelo endereço acima, ou abrindo o `index.html` no navegador. Não tem build nem dependência para instalar.

## Acessibilidade

- Respeita `prefers-reduced-motion`: com “menos movimento” ligado no sistema, as animações param.
- O cursor próprio some em telas de toque.
- Link para pular direto ao conteúdo, foco visível e textos alternativos nos elementos decorativos.
- O texto do rodapé usa a mesma cor suave do resto da página (não mais os 3,7:1 de antes), o link do rodapé é
  sublinhado e todo link e botão solto tem pelo menos 24 px de altura (WCAG 2.2, 2.5.8).
- Painel de acessibilidade (18/11/2026): ver a seção do projeto final acima.
- Conferido com o axe 4.10 em 31/10/2026, de dia e de noite, nas três versões: nenhuma falha. Nas versões Bootstrap e
  Tailwind, o laboratório deixou de ser um `<form>` sem botão de enviar, como já era na versão principal.

## Três versões: celular, tablet e computador (1/11/2026)

Pela regra 6 do linuarquivos, cada aparelho tem o seu layout:

| | Celular (até 699 px) | Tablet (700 a 1099 px) | Computador (1100 px ou mais) |
|---|---|---|---|
| Ação principal | “Pedir agora” preso embaixo, ao alcance do polegar, com o número de itens; o pedido sobe de baixo | no menu de gaveta; o pedido abre no meio | no topo, sempre à vista; o pedido abre numa gaveta à direita |
| Cardápio | faixa que rola de lado, um cartão por vez | 2 colunas | 3 colunas |
| Monte o seu pão | o montador e o pão um embaixo do outro | lado a lado | lado a lado, maior |
| Sintonizar dimensão | recolhido acima do botão de pedir | aberto no canto | aberto no canto |

Também deixou de rolar de lado no celular (o menu de gaveta e o halo do topo esticavam a página para 445 px).

## Licença

PolyForm Noncommercial 1.0.0 (`LICENSE.md`): o código pode ser lido, estudado e alterado para fins não comerciais;
uso comercial só com autorização por escrito.
