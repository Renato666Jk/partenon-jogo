# O Sul é Meu País — O Jogo das Três Estrelas ★★★

Jogo educativo em **PWA** (instalável no celular e jogável offline), criado por
**Renato Machado** — Desenvolvedor Full-Stack e Engenheiro de IA Aplicada —
como trabalho voluntário de divulgação da história, da cultura e das ideias
do movimento **O Sul é Meu País**.

▶️ **Jogar agora:** https://renato666jk.github.io/partenon-jogo/sul/

## A proposta

Conscientizar e atrair pessoas para o movimento que defende a emancipação
política e administrativa dos três estados do Sul — **Paraná, Santa Catarina
e Rio Grande do Sul** — de forma leve e educativa, no mesmo estilo do jogo
*Partenon Literário: Uma Jornada de Conhecimento*.

A identidade visual segue as cores reais do movimento: **azul e branco**,
com a bandeira azul de **três estrelas brancas** (uma para cada estado) e o
mascote do mapa PR/SC/RS como guia da jornada.

## Como o jogo funciona

- **25 fases** pelas cidades históricas dos três estados (Lapa, Laguna,
  Morretes, São Francisco do Sul, Antonina, Joinville, Ponta Grossa,
  Blumenau, Foz do Iguaçu, Pomerode, Londrina, Lages, Maringá, Itajaí,
  Paranaguá, Urussanga…), com **uma capital a cada três fases** — Curitiba,
  Florianópolis e Porto Alegre se revezando. A fase final é na Orla do Guaíba.
- **Personagens:** o jogador escolhe entre **O Sulista** e **A Sulista**, com
  animação de caminhada, pulo e queda.
- **Mascote guia:** o mascote azul do mapa dos três estados apresenta cada
  cidade, acompanha o quiz e conta o que o movimento defende.
- **Plataforma:** em cada fase, colete as **3 estrelas** e chegue à bandeira
  azul. A cada estrela coletada, aparece um cartão com uma informação sobre
  o movimento e o que ele defende (autodeterminação, bandeira, fundação em
  1992 em Laguna, impostos, cultura sulista, autonomia…).
- **Vilões:** uma **multidão variada de militantes contra o movimento** —
  homens, mulheres, jovens e idosos, todos diferentes (sem nome de partido) —
  marcha em protesto pelas fases — marchando, erguendo o cartaz e o punho,
  gesticulando e gritando — com cartazes “CONTRA O SUL!” e balõezinhos como
  “Abaixo o movimento!”. A arma secreta do Sulista e da Sulista é **jogar
  bandeiras azuis do movimento** neles (botão ★ Bandeira ou tecla F/X):
  quem é atingido **foge** da fase. Encostar de lado tira coração.
- **Pontos e Loja do Sul:** colete estrelas (+5), faça militantes fugirem
  com bandeiras (+10), acerte o quiz (+10) e conclua fases (+20). O
  **cavalo não aparece solto na fase**: ele só pode ser **comprado na
  Loja do Sul por 30 pontos** — comprando, você começa a próxima fase já
  montado, mais rápido e pulando mais alto. Na loja também há
  **helicóptero (80 pontos)** para voar por cima da multidão, **tanque de
  guerra (120 pontos)** que ao encostar nos militantes ativa o “Basta de Brasília” e espanta a multidão, **bazuca
  “Basta de Brasília” (90 pontos, 5 tiros)** com a frase escrita no tiro e
  o **ataque do gaudério (60 pontos)** — a manada de bois que atravessa a
  fase e põe a multidão para fugir, desbloqueada só depois de comprar o
  cavalo. Os tiros de bandeira têm alcance longo.
- **Quiz:** ao concluir a fase, duas perguntas — uma sobre a história do
  lugar e outra sobre o movimento. São **50 perguntas** no total.
- **Progresso salvo** no aparelho: complete uma fase para liberar a próxima.
- **Contribuição voluntária:** no início, no fim do jogo e ao final de cada
  fase há o convite para contribuir com **R$ 20 via Pix** (QR Code
  escaneável e Pix copia e cola), para manter o jogo no ar e continuar
  conscientizando sobre o movimento.

## Tecnologia

- HTML5, CSS e JavaScript puro (Canvas 2D), sem framework.
- PWA com `manifest.webmanifest` e service worker: instalável na tela
  inicial e jogável offline após a primeira abertura.
- Artes das 25 fases (uma paisagem única por cidade, sem repetição),
  sprites animados dos personagens, da multidão em protesto, do cavalo, do helicóptero, do tanque, da manada e da bazuca embutidos no jogo.
- Controles por botões na tela (celular em pé ou deitado, em tela cheia) e
  por teclado (setas ou A/D para andar, espaço/W para pular, F/X para jogar bandeiras, M para a manada, B para a bazuca).
- Publicado com GitHub Pages.

## Como rodar localmente

```bash
git clone https://github.com/Renato666Jk/partenon-jogo.git
cd partenon-jogo/sul
python3 -m http.server 8000
# abra http://localhost:8000
```

## Autor

**Renato Machado** — Desenvolvedor Full-Stack, Engenheiro de IA Aplicada e
analista de dados. Cofundador da Alpha Nova Sistemas de Software e fundador
da Tendyaaz (Radar Agtech Brasil 2022).

- GitHub: https://github.com/Renato666Jk
- Portfólio: https://renato666jk.github.io/partenon-jogo/portfolio/
- LinkedIn: https://www.linkedin.com/in/renatomachado8792
- Instagram: https://www.instagram.com/renatomachado199

---

*Trabalho voluntário, sem fins lucrativos, feito para divulgar a história e
a cultura do Sul. O Sul é o nosso país! ★★★*
