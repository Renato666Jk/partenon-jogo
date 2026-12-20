# 📚 Partenon Literário: Uma Jornada de Conhecimento

> Jogo educativo de plataforma 2D sobre a **Sociedade Partenon Literário** e a história literária e cultural de **Porto Alegre (RS)**. A criança atravessa 23 fases pelos prédios e lugares históricos da cidade, coletando Páginas Perdidas, vencendo os vilões da ignorância e aprendendo história e literatura brincando.

🎮 **Jogue agora (grátis, Android e iPhone, direto no navegador):**
**https://renato666jk.github.io/partenon-jogo/pwa/**

---

## 🎯 Objetivo do jogo

O **Partenon Literário: Uma Jornada de Conhecimento** foi criado para transformar a história da literatura gaúcha em aventura jogável. O jogo é a **porta de entrada de um projeto maior de educação e cultura** e tem três objetivos principais:

1. **Ensinar brincando** — cada fase apresenta fatos históricos reais sobre o Partenon Literário e sobre Porto Alegre, em linguagem acessível para crianças;
2. **Manter viva a memória da cidade** — os cenários são réplicas fiéis aos prédios verdadeiros, no perímetro urbano atual, para a criança reconhecer os lugares que ela vê na vida real;
3. **Aproximar crianças da leitura** — coletar páginas, responder quizzes culturais e ganhar medalhas e certificados ao longo da jornada.

### O que foi o Partenon Literário?

A **Sociedade Partenon Literário** foi fundada em Porto Alegre em **18 de junho de 1868**. Liderada por nomes como **Apolinário Porto Alegre** e **Caldre e Fião** (presidente honorário e primeiro romancista gaúcho), a sociedade organizou a vida literária do Rio Grande do Sul: publicou a **Revista Mensal** (1869–1879), manteve **biblioteca, escola e museu**, promoveu aulas noturnas gratuitas e defendeu ideias à frente do seu tempo, como a educação e a emancipação das mulheres — **Luciana de Abreu** foi pioneira ao falar em público numa tribuna. O bairro **Partenon**, em Porto Alegre, herdou o nome da sociedade. É por causa dessa história que o jogo existe.

---

## 🕹️ Como o jogo funciona

- **Escolha seu personagem:** **Theo** ou **Antônia (Toninha)** — os dois jogam as mesmas fases, com as mesmas mecânicas e movimentos. Os personagens **crescem ao longo da jornada**: começam com 6 anos na primeira fase e chegam aos 12 anos na fase final.
- **Plataforma 2D:** andar, pular, coletar artefatos e chegar à porta de saída de cada fase.
- **Páginas Perdidas:** cada artefato coletado mostra uma **informação histórica** daquela fase (13 informações por fase nas fases originais).
- **Combate:** botão de atirar **penas de tinta** para eliminar traças, livros velhos e vilões.
- **Inimigos:** **Traças do Esquecimento** tiram corações; a **Pena Dourada** protege de um ataque.
- **Vilões por dificuldade:** Vilão da Ignorância, Morcego do Esquecimento e Aranha das Teias — no Fácil é 1 vilão lento (1 acerto); no Intermediário, 3 vilões (2 acertos, cospem fumaça); no Difícil, 5 vilões rápidos (3 acertos, perseguem e atiram mais).
- **Chefões em subfases dentro dos lugares:** por exemplo, o **Ladrão do Conhecimento** na Casa de Cultura Mario Quintana, o **Ladrão das Cores** no MARGS e a **Fumaça do Esquecimento** na Usina do Gasômetro.
- **Cartão cultural + quiz:** ao fim de cada fase, um cartão cultural curto e uma pergunta abrem a próxima fase, com **estrelas (1 a 3)**, **medalha** e **certificado** por fase — e certificado final com troféu e louros.
- **Loja do Partenon:** os itens coletados viram saldo salvo no aparelho e podem ser trocados por Skate Veloz, Barquinho das Letras, Chapéu das Letras, Pena Protetora, Coração Extra, Caneta Poderosa e Luneta do Observatório.
- **Mapa de Porto Alegre:** cards grandes e roláveis, com a imagem de cada monumento, nome, status, estrelas e medalha; toque num card para ver a prévia do lugar e toque na tela para esconder/mostrar o cabeçalho e os botões.
- **Progresso salvo no aparelho** (sem conta, sem anúncios, sem chat e sem compras dentro do jogo).

### Níveis de dificuldade

| Nível | Artefatos | Traças | Corações |
|---|---|---|---|
| Fácil | 7 | 2 lentas | 4 |
| Intermediário | 10 | 3 | 3 |
| Difícil | 13 | 5 rápidas | 3 |

### As 23 fases

| # | Fase |
|---|---|
| 1 | Fundação — 1868 |
| 2 | Revista Mensal — 1869 |
| 3 | Biblioteca, escola e museu |
| 4 | A Tribuna de Luciana de Abreu |
| 5 | Bairro Partenon |
| 6 | Theatro São Pedro |
| 7 | Biblioteca Pública |
| 8 | Casa de Cultura Mario Quintana |
| 9 | Feira do Livro |
| 10 | Matriz e Piratini |
| 11 | Mercado Público |
| 12 | Museu Júlio de Castilhos |
| 13 | Igreja Nossa Senhora das Dores |
| 14 | Catedral Matriz |
| 15 | Trilhos do Conhecimento |
| 16 | Prédio do Skate |
| 17 | Solar dos Câmara |
| 18 | MARGS — Museu de Arte (chefão Ladrão das Cores) |
| 19 | Chalé da Praça XV |
| 20 | Observatório Astronômico da UFRGS (fase noturna) |
| 21 | Ponte de Pedra |
| 22 | Usina do Gasômetro (chefão Fumaça do Esquecimento) |
| 23 | Orla do Guaíba (final, com lanchinha e o barco da poluição) |

---

## 🛠️ Linguagem e tecnologias

O jogo foi desenvolvido como **PWA (Progressive Web App)** em um único arquivo HTML, para rodar em qualquer celular sem instalar nada de loja:

| Camada | Tecnologia |
|---|---|
| Linguagem principal | **JavaScript** (vanilla, sem framework) |
| Estrutura e estilo | **HTML5 + CSS3** |
| Renderização do jogo | **Canvas 2D** (HTML5 Canvas) |
| Artes e sprites | Imagens embutidas em **base64** no próprio arquivo |
| Áudio | Música embutida em loop, com início automático ao apertar **Começar fase** |
| Persistência | **`localStorage`** (progresso, estrelas, medalhas e saldo da loja salvos no aparelho) |
| Offline | **Service Worker** (`pwa/sw.js`) + **Web App Manifest** (`pwa/manifest.webmanifest`) |
| Hospedagem | **GitHub Pages** |
| Versão Android (APK) | **Flutter** (Dart) com WebView em tela cheia, compilada no **Codemagic** |

> A arquitetura original do projeto (documento de arquitetura v1) previa Flutter + Flame, SQLite/Drift offline-first e Supabase opcional para login do responsável e sincronização. A versão jogável atual é o PWA em HTML5/Canvas, escolhido por peso, controle no celular e velocidade para ter algo jogável e compartilhável por link/QR Code.

### Estrutura do repositório

```text
partenon-jogo/
├── README.md                  ← este arquivo
└── pwa/
    ├── index.html             ← o jogo completo (HTML + CSS + JavaScript + artes embutidas)
    ├── manifest.webmanifest   ← manifesto do PWA (nome, ícones, tela cheia)
    ├── sw.js                  ← service worker (cache offline)
    └── README.md              ← notas da pasta do PWA
```

---

## ⬇️ Como clonar e rodar localmente

### Pré-requisitos

- [Git](https://git-scm.com/) instalado;
- Um navegador moderno (Chrome, Safari, Firefox ou Edge);
- Opcional: [Python 3](https://www.python.org/) para servir os arquivos localmente (recomendado para o PWA e o service worker funcionarem como em produção).

### Clone via HTTPS

```bash
git clone https://github.com/Renato666Jk/partenon-jogo.git
cd partenon-jogo
```

### Clone via SSH

```bash
git clone git@github.com:Renato666Jk/partenon-jogo.git
cd partenon-jogo
```

### Rodar o jogo localmente

Sirva a pasta `pwa/` com um servidor local simples:

```bash
cd pwa
python3 -m http.server 8000
```

Depois abra no navegador:

```text
http://localhost:8000
```

> Abrir o `pwa/index.html` direto pelo arquivo também funciona para testar a jogabilidade, mas o modo PWA (instalação na tela inicial e offline) exige o servidor local ou a versão publicada no GitHub Pages.

### Instalar como aplicativo no celular

- **Android (Chrome):** abra https://renato666jk.github.io/partenon-jogo/pwa/ → menu ⋮ → **Adicionar à tela inicial / Instalar app**.
- **iPhone (Safari):** abra o link → **Compartilhar** → **Adicionar à Tela de Início**. O jogo abre em tela cheia e funciona offline depois da primeira abertura.

### Atualizar sua cópia local

```bash
git pull origin main
```

---

## 🚀 Publicação (GitHub Pages)

O jogo publicado é servido a partir da pasta `pwa/` deste repositório pelo **GitHub Pages**:

**https://renato666jk.github.io/partenon-jogo/pwa/**

Ao publicar uma nova versão, o cache do service worker (`pwa/sw.js`) é versionado para os aparelhos receberem a atualização.

---

## 👨‍💻 Quem criou

**Renato Machado** — desenvolvedor full-stack júnior e engenheiro de IA aplicada, de Porto Alegre (RS), cofundador da **Alpha Nova Sistemas de Software**.

- GitHub: [@Renato666Jk](https://github.com/Renato666Jk)
- LinkedIn: [renatomachado8792](https://www.linkedin.com/in/renatomachado8792)
- Instagram: [@renatomachado199](https://www.instagram.com/renatomachado199)

O jogo nasceu como demo educativa e porta de entrada de um projeto maior de educação e cultura, pensado para crianças, famílias e escolas conhecerem a história do Partenon Literário e de Porto Alegre de forma lúdica. Os personagens Theo e Toninha foram definidos pelo autor — a Toninha é inspirada na filha dele, Antônia Luiza.

---

## 📄 Licença e uso

Projeto autoral de **Renato Machado**. Todos os direitos reservados ao autor. O jogo pode ser jogado e compartilhado gratuitamente pelo link oficial acima; para uso em escolas, redes de ensino ou qualquer uso comercial/licenciamento, entre em contato com o autor pelo GitHub ou LinkedIn.
