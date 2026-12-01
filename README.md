# livia-oliveira-sites
Landing pages da psicóloga Lívia Oliveira: curso Carreira com Sentido, consultoria e atendimento psicológico

Site estático (HTML, CSS e JS puros, sem build) publicado pelo GitHub Pages em
https://liviaoliveira.me/ (domínio próprio, definido no arquivo `CNAME`). O endereço antigo do GitHub Pages
redireciona automaticamente para o domínio. `robots.txt` aponta para o `sitemap.xml`.

## Páginas

| Arquivo | Para quem | O que faz |
|---|---|---|
| `index.html` | Bio do Instagram | Página de links: curso, quiz, calculadora, materiais gratuitos, consultoria, terapia, WhatsApp da Thaís e Instagram |
| `curso/index.html` | Psicólogas (anúncios) | Versão A (`pgA`) da página de vendas do Carreira com Sentido (checkout Hotmart), com o vídeo da árvore. Página de destino dos anúncios da Meta e a página indexada (sitemap) |
| `curso/b/index.html` | Psicólogas (bio, links internos e anúncios) | Versão B (`pgB`): página do curso para a bio, os links internos do site e também anúncios (https://liviaoliveira.me/curso/b/). `noindex`, canonical para `/curso/` e fora do sitemap |
| `curso/versao-b/index.html` | Psicólogas (anúncios, teste A/B/C) | Versão C (`pgC`), hero "Fios que se organizam" (canvas em `curso/versao-b/hero-fios.js` e `hero-fios.css`). Usada nos anúncios do teste A/B/C; nenhuma página do site aponta para ela e o "Curso" do rodapé dela leva para `curso/b/`. `noindex`, canonical para `/curso/` e fora do sitemap |
| `curso/inscricao/index.html` | Psicólogas (vindas das 3 versões do curso) | Pré-página de inscrição (https://liviaoliveira.me/curso/inscricao/): pede só nome, e-mail e WhatsApp, guarda o contato e manda para o checkout da Hotmart com nome, e-mail e celular já preenchidos (sobra só CPF e pagamento). Comportamento em `curso/inscricao/script.js`. Sem menu, sem barra fixa e sem links de saída além do WhatsApp e do rodapé legal. `noindex`, canonical para `/curso/` e fora do sitemap |
| `consultoria/index.html` | Psicólogas | Inscrição na Consultoria 1:1 (formulário que envia ao Google Forms) |
| `terapia/index.html` | Pacientes adultos | Psicoterapia com agenda completa: lista de interesse (formulário que envia ao Google Forms, o mesmo de `terapia/b/`) e indicação de profissionais pelo WhatsApp da Thaís. Não há conversa inicial |
| `calculadora/index.html` | Psicólogas (anúncios) | Calculadora do valor da sessão (`pgCalc`), isca dos anúncios: custos, imposto, faltas e meta dão o custo por sessão, o valor mínimo e o ideal (conta em `calculadora/script.js`). No resultado, o contato opcional ("Quer ajuda para colocar esse valor em prática?", enviado à Lambda `livia-leads`), o convite para o curso (`curso/b/`, com as UTMs), o WhatsApp e o link para o quiz. No sitemap |
| `quiz/index.html` | Psicólogas (anúncios de Lead) | Quiz "Você está pronta para viver da clínica?" (`pgQuiz`): 5 perguntas de sim ou não, resultado na hora (faixa `base` com 0 ou 1 sim, `meio` com 2 ou 3, `pronta` com 4 ou 5), contato (nome, e-mail, WhatsApp e consentimento, enviado à Lambda `livia-leads`) e, depois do envio, o plano por pergunta e o convite para o curso (`curso/b/`) e o WhatsApp. Perguntas, textos e envio em `quiz/script.js`. No sitemap |
| `materiais/index.html` e `materiais/<slug>/index.html` | Psicólogas (anúncios de Lead) | Materiais gratuitos (`pgMat`): hub com 6 cards e as páginas `mensagens`, `faltas`, `etica`, `reajuste`, `posts` e `indicacoes`. Texto estático no HTML; os itens além dos abertos ficam borrados até o cadastro (nome, e-mail, WhatsApp e consentimento, enviado à Lambda `livia-leads`), que libera os 6 materiais (localStorage `livia_mat_ok`). Botões Copiar, Baixar PDF (pede o cadastro antes; liberado, baixa direto o PDF pronto de `materiais/pdf/<slug>.pdf` como `Livia-Oliveira-<slug>.pdf` no computador e no celular, inclusive no navegador do WhatsApp; no navegador do Instagram/Facebook, que não salva arquivos, abre um painel abaixo do botão com receber o PDF no WhatsApp da Lia, abrir no navegador do celular, ver o PDF ali e copiar o link; PDFs gerados por `_catalogo/pdfs.py`), checklist ético, convite para o curso (`curso/b/`) e WhatsApp. Comportamento em `materiais/material.js`, visual e impressão em `materiais/style.css`. No sitemap |
| `privacidade/index.html` | Todos (app da Meta e anúncios) | Política de Privacidade (LGPD), linkada no rodapé de todas as páginas. Carrega o `site.js` normalmente (com rastreamento) |
| `termos/index.html` | Todos | Termos de Uso (curso, consultoria, lista da terapia, uso do site), linkados no rodapé de todas as páginas ao lado da Política de privacidade. Carrega o `site.js` normalmente (com rastreamento) |
| `black-friday/index.html` | Psicólogas (Black Friday 2026) | Página de venda da Black Friday do curso (`pgBF`, https://liviaoliveira.me/black-friday/): de R$ 860 por R$ 499,99, contagem regressiva, 10 módulos, depoimentos, garantia, FAQ, 3 botões de compra e o botão fixo do celular. Depois do prazo mostra "A Black Friday terminou" e os botões levam para `curso/b/`. No sitemap. Veja a seção "Black Friday 2026" |
| `black/index.html` | Atalho | https://liviaoliveira.me/black/ redireciona para `black-friday/` com a mesma query (`location.replace` + `location.search`, e meta refresh de reserva). `noindex`, fora do sitemap |

## Black Friday 2026

**Encerrada em 30/11/2026 às 23h59.** Desde 01/12 (demanda 65a1424e) `BF.encerrada = true` no `bf.js` e o `<html>` das 17 páginas vem com `class="bf-fim"`: o preço normal (R$ 860, 12x de R$ 71,67, oferta `n2h6k72h`) aparece com qualquer relógio e até sem JavaScript; `black-friday/` mostra "A Black Friday terminou" e saiu do sitemap. Para uma nova campanha: `BF.encerrada = false`, novo `BF.fim`, tirar o `class="bf-fim"` do `<html>` e subir o `?v=` do `bf.js`.

Campanha do Carreira com Sentido decidida pelo Edu em 24/11/2026: oferta da Hotmart `qu4x7j2d` (R$ 499,99 à vista ou
12x de R$ 41,67 sem juros) até segunda, 30/11/2026, às 23h59 de Brasília. Preço normal: oferta `n2h6k72h`, R$ 860 ou
12x de R$ 71,67.

- **Configuração única** em `assets/js/bf.js`:
  `window.BF = { fim: "2026-11-30T23:59:59-03:00", oferta: "qu4x7j2d", preco: "499,99", parcela: "41,67", de: "860" }`
  (mais `BF.valor` = 499.99, usado nos eventos) e `window.bfAtiva()`, que compara a hora do aparelho com `BF.fim`.
- **Fim automático, sem deploy**: o `bf.js` é carregado sem `defer` no `<head>` (antes do `site.js`) de todas as páginas
  com Black Friday: home, `curso/`, `curso/b/`, `curso/versao-b/`, `curso/inscricao/`, `black-friday/`, materiais
  (hub e as 6), quiz e calculadora. O HTML já vem com o conteúdo da Black Friday; depois de `BF.fim`, o script põe a
  classe `bf-fim` no `<html>` antes de pintar, e o `assets/css/bf.css` esconde o que tem `data-bf="on"` (preço de BF,
  faixa, botões da BF) e mostra o que tem `data-bf="off"` (o texto e o preço normais). Não há "piscar" de preço. Se o
  prazo acabar com a página aberta, a troca acontece na hora (evento `bf:fim`). Na impressão e nos PDFs dos materiais
  vale sempre o preço normal.
- **Faixa do topo** (`a.bf-faixa`, fixa no topo; os cabeçalhos descem a altura dela): "Black Friday: de R$ 860 por
  R$ 499,99, termina em <contagem>" (`data-bf-contagem`), com link para `black-friday/`. No curso e na home o link
  leva a query da visita (pelo `site.js`); nos materiais, quiz e calculadora vai com
  `utm_source=site&utm_medium=<página>&utm_campaign=ccs_bf` (`materiais`, `materiais_<slug>`, `quiz`, `calculadora`),
  e o bloco do curso dessas páginas ganha o preço de BF e o botão "Ver a oferta de Black Friday". Terapia
  (`terapia/` e `terapia/b/`) fica sem nada de Black Friday.
- **Páginas do curso**: as linhas de preço (`.preco-linha`, hero, oferta e barra fixa) têm as duas versões; durante a
  BF, "de R$ 860 por R$ 499,99 · 12x de R$ 41,67 sem juros (Black Friday até 30/11)". O `view_offer`/`ViewContent`
  sai com value 499.99 durante a BF (860 depois), pela função `valorOferta()` do `site.js`.
- **Pré-página** (`curso/inscricao/script.js`): enquanto `bfAtiva()`, o link da Hotmart usa `off=qu4x7j2d` (para quem
  vem de qualquer página do curso, não só da `black-friday/`) e o `begin_checkout`/`InitiateCheckout` sai com value
  499.99; depois volta para `n2h6k72h` e 860. No topo, durante a BF, a linha "Preço de Black Friday: R$ 499,99 ou 12x
  de R$ 41,67 sem juros, até 30/11 às 23h59", e as formas de pagamento mostram o preço de BF.
- **`pgBF`**: a página `black-friday/` carrega o `site.js` com `data-pagina="pgBF"`; os botões (`a.checkout`) vão para
  `../curso/inscricao/?pg=pgBF` com a query da visita, `CliqueComprar` e `ViewContent` levam `content_category` `pgBF`,
  e a pré-página aceita `pgBF` (lista `PAGINAS`), então o `sck` da Hotmart termina em `|pgBF`
  (ex.: `sck=ig|stories|ccs_bf|pgBF`; sem UTM, `direto|pgBF`).
- **Desligar antes ou estender**: mude `BF.fim` no `assets/js/bf.js` (ex.: `"2026-12-01T23:59:59-03:00"` para
  estender um dia, ou uma data já passada para encerrar agora) e suba o `?v=` do `bf.js` em todas as páginas que o
  carregam. Ao estender, ajuste também os textos fixos "até 30/11" (faixa, linhas de preço, FAQ, pré-página e a imagem
  `og-black-friday.jpg`). Encerrar ou estender a oferta `qu4x7j2d` na própria Hotmart é separado do site.
- **Testar**: `?bf_agora=<data ISO>` simula a hora do aparelho, só em localhost/127.0.0.1 (no site publicado é
  ignorado). Ex.: http://localhost:8000/black-friday/?bf_agora=2026-12-01T03:00:01Z mostra a página depois do prazo.
  `tests/black_friday.py` cobre a página, a contagem, os botões, a pré-página, o atalho `black/`, a faixa e o "depois".
- **Depois da campanha** (limpeza opcional): tirar os elementos `data-bf="on"`, o atributo `data-bf="off"`, o `bf.js`
  e o `bf.css` das páginas; até lá, tudo continua funcionando sozinho no preço normal.

## Como editar

- Textos: direto no HTML de cada página. Não use travessão; prefira vírgula, ponto ou dois-pontos.
- Links e imagens: sempre com caminho relativo (`assets/...` na raiz, `../assets/...` nas subpastas). Nunca comece com `/`.
- Links para o curso: a bio (`index.html`) e os links internos do site (consultoria, terapia, rodapés) apontam para `curso/b/`. Não crie links para `curso/versao-b/` (só o próprio rodapé dela, que leva para `curso/b/`). A versão A (`curso/`) fica só para os anúncios (tráfego pago): use `https://liviaoliveira.me/curso/` nos anúncios da Meta e não crie links internos para ela.
- Visual: `assets/css/site.css`, `curso/style.css` e `terapia/style.css` (cores da marca nas variáveis do topo; veja a seção Visual).
- Comportamento: `assets/js/site.js` (UTMs, botões de compra, barra fixa, máscara de WhatsApp e formulários).
- Botões de compra do curso: têm a classe `checkout` e apontam para a pré-página com o `pg` da versão
  (`inscricao/?pg=pgA` em `curso/`, `../inscricao/?pg=pgB` em `curso/b/`, `../inscricao/?pg=pgC` em
  `curso/versao-b/`). Não crie links para `pay.hotmart.com` nas páginas do curso: só a pré-página monta o link.
- WhatsApp de destino: as páginas para psicólogas (`curso/`, `curso/b/`, `curso/versao-b/`, `curso/inscricao/`,
  `calculadora/`, `quiz/`, `materiais/` e `consultoria/`) mandam para a Lia, assistente da equipe
  (`https://wa.me/5511910607651`), que tira as dúvidas e depois passa para a Thaís. O número da Thaís
  (`https://wa.me/5551992597638`) só aparece em links que dizem "Thaís" (como o "WhatsApp da Thaís" dos rodapés), na
  home (`index.html`), na terapia (`terapia/` e `terapia/b/`) e nas páginas legais (`termos/` e `privacidade/`). No
  `site.js`, `WHATSAPP_LIA` e `WHATSAPP_THAIS`: o formulário da consultoria (`data-lead="consultoria"`) usa a Lia, a
  lista da terapia usa a Thaís. O `tests/check.py` confere essa regra em todos os `index.html`.
- Formulários: cada campo enviado ao Google Forms tem `data-entry="entry.XXXX"`; campos sem `data-entry` não são enviados.
- Imagens: `_catalogo/preparar_assets.py` gera os WebP e as imagens Open Graph sem texto (`og-curso.jpg`, `og-consultoria.jpg`, `og-terapia.jpg`) a partir do ensaio (recortes e tamanhos no topo do arquivo) e copia os vídeos. As imagens de prévia com título vêm do `_catalogo/og.py` (veja "Prévia dos links" abaixo).
- Página de terapia: siga o Código de Ética e a resolução do CFP sobre publicidade (sem preço, sem promessa de resultado, sem depoimento de paciente).

## Visual

Identidade do site da Lívia, https://carreiracomsentido.com.br/ (cores convertidas de oklch para hex):

| Cor | Hex | Uso |
|---|---|---|
| Vinho | `#6E172C` | Cor principal: títulos, botão principal, seções escuras |
| Rosé | `#DBA8AD` | Destaques e itálicos sobre fundo escuro; botão sobre fundo vinho (texto vinho) |
| Azul petróleo | `#264056` | Trecho itálico dos títulos no fundo claro; seções escuras alternativas |
| Creme | `#FCFAF6` | Fundo base e texto sobre fundo escuro |
| Texto | `#1E1212` | Texto corrido |
| Texto suave | `#605151` | Texto de apoio |
| Realce | `#F5ECEA` | Fundo de cards e seções de realce |
| Borda | `#E5D3D2` | Bordas e divisórias |

- Gradientes (com hex de reserva antes do oklch): vinho `oklch(32% .12 10)` a `oklch(40% .13 18)`, petróleo
  `oklch(32% .05 245)` a `oklch(40% .06 240)`, sempre a 135°.
- Seções alternam creme, vinho (texto creme, destaques em rosé) e petróleo (texto creme).
- Botões em pílula: principal vinho com texto creme; secundário com borda vinho a 30% e texto vinho; sobre fundo
  vinho ou petróleo, rosé com texto vinho (hover creme). Cards com raio de .5rem.
- Títulos (h1 a h3 e itálicos de destaque): Noto Serif Display extra condensada (`font-stretch: 62.5%`), peso 500,
  `line-height: 1.02`, carregada do Google Fonts. O trecho final do título vai em `<em>`: itálico numa linha
  própria, petróleo no fundo claro e rosé no escuro. O espaçamento entre letras fica na variável `--titulo-ls`.
- Texto: Helvetica Neue (fonte do sistema, sem download), com `letter-spacing: -.015em`.
- Favicon (`assets/img/favicon.svg`): vinho com o monograma em creme. Os PNG e o ICO não têm script de geração.

### Páginas de captação: sistema de temas (materiais, quiz e calculadora)

- CSS comum em `assets/css/captacao.css` (carregado depois do `site.css`); o que é só dos materiais fica em `materiais/style.css`.
- Cada página tem `data-tema` no `<body>` (`materiais`, `mensagens`, `faltas`, `etica`, `reajuste`, `posts`, `indicacoes`, `quiz`, `calculadora`). O tema define a cor (`--tema`, `--tema-grad`, `--tema-suave`): vinho para materiais, mensagens, etica, posts e quiz; petróleo para faltas, reajuste, indicacoes e calculadora. Rosé é sempre o acento.
- Ícones de traço em SVG (variáveis `--ic-*` no topo do `captacao.css`), aplicados por máscara em `.tema-ic`: balão (mensagens), calendário (faltas), escudo com check (etica), gráfico (reajuste), câmera (posts), pessoas (indicacoes), interrogação (quiz) e calculadora.
- Capa (`.capa`): gradiente do tema, foto da Lívia em arco de 120x140px acima do título no celular (selo do ícone fora da foto, só na borda) e em arco à direita a partir de 900px (`<picture>` com a versão `-q` quadrada de 320x320 e a 4:5), resumo em itens com check (`.capa__chips`, sem formato de pílula). O hub tem a linha de confiança (`.capa__confianca`) e o botão "Ver os 6 materiais" (âncora `#materiais`).
- Fotos (geradas por `_catalogo/preparar_assets.py`): hub 0709, mensagens 0730, faltas 0760, etica 0739 no desktop e 0745 no celular (na 0739 ela olha para baixo e o rosto some no arco pequeno), reajuste 0720, posts 0799, indicacoes 0692, quiz 0906, calculadora 0718.
- Cartão de cadastro dos materiais (`.mat-libera`): linha da autora com o avatar (`avatar-1204.webp`) no topo e "Sem spam" abaixo do botão. O trecho borrado (`.mat-trava`) some em creme antes do topo do cartão.
- Cards do hub e "Outros materiais" levam o `data-tema` de cada material (faixa e ícone na cor dele).

### Prévia dos links (og:image no WhatsApp)

Cada página tem a própria imagem de prévia (1200x630, JPEG, menos de 200 KB) em `assets/img/`: fundo da cor do tema
(creme na página inicial), foto do ensaio em arco e título em Noto Serif Display, com o trecho final em itálico rosé.
Foto e título ficam no quadrado central de 630x630, porque o WhatsApp às vezes recorta a prévia para quadrado ou mostra
em miniatura. As tags usam URL absoluta (`https://liviaoliveira.me/assets/img/...`) com `og:image`,
`og:image:secure_url`, `og:image:type`, `og:image:width`, `og:image:height`, `og:image:alt` e `twitter:image`.

| Página | og:image | Foto |
|---|---|---|
| `index.html` | `og-home.jpg` | 1204 |
| `curso/`, `curso/b/`, `curso/versao-b/` e `curso/inscricao/` | `og-curso-v2.jpg` | 0688 |
| `black-friday/` | `og-black-friday.jpg` | 0688 |
| `materiais/` | `og-materiais.jpg` | 0709 |
| `materiais/mensagens/` | `og-mat-mensagens.jpg` | 0730 |
| `materiais/faltas/` | `og-mat-faltas.jpg` | 0760 |
| `materiais/etica/` | `og-mat-etica.jpg` | 0745 |
| `materiais/reajuste/` | `og-mat-reajuste.jpg` | 1340 |
| `materiais/posts/` | `og-mat-posts.jpg` | 1301 |
| `materiais/indicacoes/` | `og-mat-indicacoes.jpg` | 0692 |
| `quiz/` | `og-quiz.jpg` | 0906 |
| `calculadora/` | `og-calculadora.jpg` | 0686 |
| `consultoria/` | `og-consultoria.jpg` (sem texto) | 0730 |
| `terapia/` e `terapia/b/` | `og-terapia.jpg` (sem texto) | 0973 |

- `og-curso.jpg` (sem texto) não é usada pelas páginas, mas fica no site para os anúncios.
- Regenerar: `/Users/educloud/orquestra/.venv/bin/python _catalogo/og.py` (ou só uma: `og.py og-quiz.jpg`). Títulos,
  fotos e recortes ficam na lista `OG` no topo do arquivo; precisa de internet (fonte do Google Fonts) e do Chromium do
  playwright. O script para com erro se o texto não couber no quadrado central. Depois de gerar, abra cada imagem e confira
  o rosto inteiro, o título sem cortar e os acentos.
- O WhatsApp e o Facebook guardam a prévia em cache pela URL da imagem: ao trocar uma imagem, gere com outro nome
  (ex.: `og-curso-v3.jpg`) e atualize as tags, em vez de sobrescrever o arquivo.
- O mesmo script gera `_catalogo/whatsapp-perfil-640.jpg` (640x640, sem texto, foto 1204 com folga para o recorte
  redondo do WhatsApp), que não é publicado no site.

## Rastreamento (GTM, Pixel da Meta, GA4)

No topo de `assets/js/site.js`:

```js
const CONFIG = { gtmId: "", metaPixelId: "1197036460960933", ga4Id: "G-XH74VZSNZ2" };
```

Cada script só é carregado se o ID estiver preenchido (Pixel da Meta da conta de anúncios da Lívia e GA4 da propriedade
559914633; sem GTM). Os eventos vão para o `dataLayer` (`begin_checkout`, `view_offer`, `generate_lead`), para o GA4 e,
no Pixel, viram `InitiateCheckout`, `ViewContent` e `Lead`. Os eventos `clique_comprar`, `cadastro_checkout`,
`escolha_pagamento`, `quiz_inicio`, `quiz_completo`, `contato_calculadora`, `material_copiar` e `material_pdf` viram
os eventos personalizados (`trackCustom`) `CliqueComprar`, `CadastroCheckout`, `EscolhaPagamento`, `QuizInicio`,
`QuizCompleto`, `ContatoCalculadora`, `MaterialCopiar` e `MaterialPDF`; `material_view` vira `ViewContent`.

As 3 versões do curso carregam o `site.js` com `data-pagina` na tag `<script>`, que diz qual versão vendeu:

| Sufixo | Página | Versão |
|---|---|---|
| `pgA` | `curso/` | A (anúncios) |
| `pgB` | `curso/b/` | B (bio, links internos e anúncios) |
| `pgC` | `curso/versao-b/` | C (anúncios, teste A/B/C) |
| `pgCalc` | `calculadora/` | Calculadora do valor da sessão (sem checkout) |
| `pgQuiz` | `quiz/` | Quiz "Você está pronta para viver da clínica?" (sem checkout) |
| `pgMat` | `materiais/` | Materiais gratuitos, hub e as 6 páginas (sem checkout) |
| `pgBF` | `black-friday/` | Black Friday 2026 (veja a seção "Black Friday 2026") |
| `pgInsc` | `curso/inscricao/` | Pré-página de inscrição. Só identifica a página: não é sufixo de `sck` |

### Funil do curso: página do curso, inscrição, Hotmart preenchida

1. Página do curso (A, B ou C): o botão "Quero minha vaga"/"Quero me inscrever" (`a.checkout`) leva para
   `curso/inscricao/` com `pg=pgX` e a query da visita (`utm_*`, `fbclid`). O clique dispara `clique_comprar`
   (GA4/`dataLayer`) e `CliqueComprar` (Pixel, `trackCustom`, com `content_category` `pgX`). Não dispara mais
   `InitiateCheckout`.
2. Pré-página `curso/inscricao/`: nome, e-mail e WhatsApp (mais o honeypot `empresa`, fora da tela). No envio,
   `curso/inscricao/script.js`:
   - dispara o advanced matching do Pixel (`fbq('init', pixel, {em, ph, fn})`, o Pixel faz o hash; nada de dados
     pessoais no GA4 nem no `dataLayer`), `begin_checkout` (`InitiateCheckout`, 860 BRL, `content_name` "Carreira com
     Sentido", `content_category` `pgX`; é o único `InitiateCheckout` do funil do curso) e `cadastro_checkout`
     (`CadastroCheckout` no Pixel). Não dispara `Lead` (reservado à calculadora e ao quiz);
   - manda o cadastro por `fetch` POST JSON (`keepalive`) para a constante `CADASTRO_URL` no topo do script: Lambda
     `livia-leads` (Function URL, tabela DynamoDB `livia-leads`, região `sa-east-1`, CORS para
     https://liviaoliveira.me e localhost:8000). Campos: `nome`, `email`, `whatsapp` (só dígitos), `pagina` (`pgX`),
     `src`, `sck`, `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `url`, `consentimento`,
     `fbp`, `fbc` e `empresa` (honeypot; a Lambda ignora o cadastro se vier preenchido);
   - espera no máximo 1,5 s pelo cadastro e vai para a Hotmart de qualquer jeito (erro ou demora da Lambda nunca
     bloqueiam a compra).
3. Hotmart: `https://pay.hotmart.com/M100028858P?off=n2h6k72h&checkoutMode=10` + `src`, `sck`, os `utm_*` e o `fbclid`
   da visita + `name`, `email`, `phoneac` (DDD) e `phonenumber` (resto do número). A Hotmart preenche nome, e-mail,
   confirmação de e-mail e celular; sobra só CPF e pagamento.

No link da Hotmart, `src` = `utm_source|utm_medium|utm_campaign|utm_content` e `sck` = o mesmo + `|pgX`, com o
sufixo da versão da página de origem no fim (ex.: `sck=meta|paid|ccs_frio_criativos|V01|pgA`; sem UTM: `sck=direto|pgX`;
sem `pg` na URL da pré-página vale `pgB`; um `sck` já pronto na URL é usado como veio). Assim o relatório da Hotmart
mostra o anúncio e a versão da página de cada venda. Os eventos do curso levam `content_name` "Carreira com
Sentido" e `content_category` `pgX`. `view_offer`/`ViewContent` sai uma vez por carregamento, quando o topo da seção
`#oferta` passa da metade da tela. Na pré-página só sai o `PageView` padrão.

As páginas de terapia (`terapia/` e `terapia/b/`) carregam o `site.js` com `data-sem-rastreamento`: sem Pixel, GA4 nem
GTM (conteúdo de saúde pode fazer a Meta restringir o Pixel); formulário, máscara e validação funcionam igual. O
`tests/check.py` confere isso. Ao mudar o `site.js`, suba o `?v=` dele em todas as páginas.

A calculadora (`calculadora/`) não tem link da Hotmart nem `#oferta`, então não dispara `InitiateCheckout` nem o
`ViewContent` automático. O `calculadora/script.js` chama o `window.siteTrack`: `generate_lead` (`Lead`) com
`content_name` "calculadora_sessao" e `content_category` "calc" quando o resultado aparece pela primeira vez no
carregamento, e `view_offer` (`ViewContent`) com `content_name` "calculadora_para_curso" no clique em "Conhecer o curso".
O contato opcional depois do resultado dispara `contato_calculadora` (`ContatoCalculadora` no Pixel, `trackCustom`),
não outro `Lead`, e mostra "Pronto! A equipe da Lívia vai te chamar no WhatsApp." mesmo se a Lambda falhar.

### Quiz e contato da calculadora: Lambda livia-leads

O quiz (`quiz/`) não tem link da Hotmart nem `#oferta`. O `quiz/script.js` chama o `window.siteTrack`:

| Momento | GA4 / `dataLayer` | Pixel |
|---|---|---|
| Toque em "Começar o quiz" (uma vez por carregamento) | `quiz_inicio` | `QuizInicio` (`trackCustom`) |
| 5ª resposta (com `pontos` e `faixa`) | `quiz_completo` | `QuizCompleto` (`trackCustom`) |
| Envio do contato válido (`content_name` "quiz", `content_category` a faixa) | `generate_lead` | `Lead` (o único `Lead` da página; é o evento das campanhas de Lead do quiz) |
| Clique em "Conhecer o curso" (`content_name` "quiz_para_curso") | `view_offer` | `ViewContent` |

O quiz não dispara `InitiateCheckout`. O "Conhecer o curso" e o "Prefiro ver o curso agora" levam para `curso/b/` com os
`utm_*` da visita e `utm_content` acrescido de `_quiz_<faixa>` (sem UTM: `utm_source=site&utm_medium=quiz&
utm_campaign=ccs_quiz&utm_content=quiz_<faixa>`).

O contato do quiz e da calculadora usa o `window.siteContato` do `site.js` (constante `CADASTRO_URL` no `site.js`, a mesma
Lambda da pré-página): mesma validação e máscara da pré-página, consentimento obrigatório (checkbox com link para a
Política de privacidade), honeypot `empresa`, advanced matching do Pixel e espera de no máximo 1,5 s (erro ou demora
da Lambda nunca travam a página). Campos enviados: os mesmos da pré-página (`nome`, `email`, `whatsapp`, `pagina`,
`src`, `sck` com `|pgQuiz` ou `|pgCalc`, `utm_*`, `url`, `consentimento`, `fbp`, `fbc`, `empresa`; sem `forma`) mais:

| Campo | Quiz | Calculadora |
|---|---|---|
| `ferramenta` | `quiz` | `calculadora` |
| `resultado` | faixa: `base`, `meio` ou `pronta` | `minimo=<valor mínimo>;ideal=<valor ideal>;custo=<custo por sessão>` (reais arredondados, como na tela) |
| `respostas` | `S` ou `N` por pergunta, na ordem (ex.: `S,N,S,N,S`) | não vai |
| `pontos` | número de "sim", como texto (`"0"` a `"5"`) | não vai |

### Materiais gratuitos

As páginas `materiais/<slug>/` não têm link da Hotmart nem `#oferta`. O cadastro usa o mesmo `window.siteContato`
(espera de no máximo 0,8 s; o material abre mesmo se a Lambda falhar) com `pagina` `pgMat`, `ferramenta` `material`
e `resultado` igual ao slug (`mensagens`, `faltas`, `etica`, `reajuste`, `posts` ou `indicacoes`). O envio grava
`localStorage` `livia_mat_ok` = `1`, e um script no `<head>` abre liberadas as próximas páginas (o cadastro libera os 6).

Liberação por link: com `?acesso=wa` (ou `&acesso=wa`) na URL, a página já abre liberada, com o mesmo efeito do
cadastro (o script do `<head>` aplica `html.mat-ok` na hora e grava `livia_mat_ok` = `1` quando o `localStorage`
funciona; em modo privado ou no navegador do Instagram vale só para aquela visita). É o link que a Lia manda pelo
WhatsApp para quem já se cadastrou e abre o material em outro navegador, por exemplo
`https://liviaoliveira.me/materiais/mensagens/?acesso=wa`. O hub `materiais/` não tem bloqueio.
No hub, `https://liviaoliveira.me/materiais/?acesso=wa` grava `livia_mat_ok` = `1` e acrescenta `?acesso=wa` aos
links dos 6 materiais, para abrirem liberados mesmo onde o `localStorage` falha.

O `materiais/material.js` chama o `window.siteTrack`:

| Momento | GA4 / `dataLayer` | Pixel |
|---|---|---|
| Carregamento (`content_name` "material_<slug>") | `material_view` | `ViewContent` |
| Carregamento com `?acesso=wa` (`material` = slug) | `material_liberado_link` | (não vai) |
| Envio do contato válido (`content_name` "material_<slug>", com advanced matching) | `generate_lead` | `Lead` |
| Clique em Copiar (`material` = slug) | `material_copiar` | `MaterialCopiar` (`trackCustom`) |
| Clique em Baixar PDF com o material liberado (`material` = slug, `modo` = `download`) ou, no navegador do Instagram/Facebook, numa opção do painel (`modo` = `whatsapp`, `externo` ou `ver`); o `modo` vai só para o GA4/`dataLayer` | `material_pdf` | `MaterialPDF` (`trackCustom`) |
| Clique em Baixar PDF antes do cadastro (`material` = slug) | `material_pdf_bloqueado` | (não vai) |
| Clique em "Conhecer o curso" (`content_name` "material_para_curso") | `view_offer` | `ViewContent` |

"Conhecer o curso" leva para `curso/b/?utm_source=material&utm_medium=site&utm_campaign=ccs_material&utm_content=mat_<slug>`.

#### Baixar PDF

O público dos materiais chega pelos anúncios da Meta, quase sempre no celular e no navegador embutido do
Instagram/Facebook, onde não dá para salvar arquivos. O botão `#mat-pdf` ("Baixar PDF", `materiais/material.js`) faz:

- **Antes do cadastro** (sem `html.mat-ok`): não baixa. Rola até o cartão de cadastro (`#contato`), foca o primeiro
  campo e mostra, perto do botão de envio, "Cadastre-se grátis para baixar o material completo em PDF."
  (`.mat-libera__pdf`). Evento `material_pdf_bloqueado`.
- **Liberado, em qualquer navegador normal** (computador, celular e o navegador do WhatsApp): baixa direto o PDF pronto
  `materiais/pdf/<slug>.pdf` (link temporário com `download="Livia-Oliveira-<slug>.pdf"`). Evento `material_pdf` com
  `modo` `download`. O botão não chama mais `window.print()`; a folha de impressão continua para quem usa Ctrl+P.
- **Liberado, no navegador embutido** (regex `EMBUTIDO`: Instagram, Facebook, Line, WebView do Android): não navega.
  Abre logo abaixo do botão o painel `#mat-pdf-painel` (foco nele; fecha no X, no Esc ou num novo clique no botão;
  some na impressão) com o título "O navegador do Instagram não deixa salvar arquivos" e as opções:
  "Receber o PDF no WhatsApp" (`wa.me/5511910607651` da Lia com "Oi! Quero o PDF do material <título curto>", título
  pelo mapa `TITULOS` do `material.js`; `modo` `whatsapp`), "Abrir no navegador do celular" (`intent://` do Chrome no
  Android, com fallback para o PDF; `x-safari-https://` no iPhone/iPad; com a dica dos três pontinhos; `modo`
  `externo`), "Ver o PDF aqui" (abre `../pdf/<slug>.pdf` na mesma aba, como antes; `modo` `ver`) e "Copiar link do
  PDF" (copia `https://liviaoliveira.me/materiais/pdf/<slug>.pdf` e mostra "Link copiado. Cole no Safari ou no Chrome.").

A folha de impressão esconde cabeçalho, rodapé, formulário, botões e "Outros materiais", e mostra os blocos `.so-print`
de cada página (ocultos na tela): a linha "Lívia Oliveira · Psicóloga clínica · CRP 07/18713 · Materiais gratuitos"
no topo (`.mat-print-topo`), o aviso "Este é só o começo do material..." com o link da página (`.mat-print-aviso`, só
aparece com o material bloqueado) e, no fim do convite do curso, os links do curso (`utm_source=pdf`,
`utm_medium=material`, `utm_campaign=<slug>`), do WhatsApp da Lia e do hub de materiais (`.mat-print-fim`). Os links
desses blocos são absolutos (`https://liviaoliveira.me/...`) porque precisam funcionar dentro do PDF.

Diagramação da folha: A4 com margens de 18 mm nas laterais (18 mm em cima, 20 mm embaixo) e todo o conteúdo na mesma
linha de margem (o `.wrap` perde o recuo da tela na impressão). Rodapé de cada página pelas caixas do `@page`:
"Lívia Oliveira · Psicóloga clínica · CRP 07/18713" à esquerda e "liviaoliveira.me/materiais  N de T" à direita.
Corpo em 10,5 pt, títulos dos itens em 14 pt, cards sem sombra e sem quebra no meio, convite do curso inteiro num bloco
só no fim. Depois de mexer na folha de impressão ou no texto de um material, rode `_catalogo/pdfs.py` e commite os PDFs.

Os 6 PDFs estáticos de `materiais/pdf/` saem dessa mesma folha de impressão, pelo `_catalogo/pdfs.py` (Playwright e
Chromium; abre cada material liberado num servidor local, sem Pixel, GA4 nem Lambda, e confere o texto de cada PDF).
**Sempre que o texto de um material mudar, rode o script de novo e commite os PDFs junto**, senão quem baixa pelo
celular recebe a versão antiga:

```sh
/Users/educloud/orquestra/.venv/bin/python _catalogo/pdfs.py              # os 6
/Users/educloud/orquestra/.venv/bin/python _catalogo/pdfs.py faltas       # só um
```

## Verificar

```sh
/Users/educloud/orquestra/.venv/bin/python _catalogo/preparar_assets.py   # gera imagens e copia vídeos
/Users/educloud/orquestra/.venv/bin/python tests/check.py                  # verificações
/Users/educloud/orquestra/.venv/bin/python tests/lista_terapia.py          # formulário da lista (terapia/) no Chromium, sem enviar ao Google
/Users/educloud/orquestra/.venv/bin/python tests/rastreamento_curso.py     # Pixel, GA4, links para a pré-página e CliqueComprar nas 3 versões do curso, no Chromium
/Users/educloud/orquestra/.venv/bin/python tests/inscricao.py              # pré-página: erros, cadastro (Lambda interceptada), link da Hotmart e eventos (durante e depois da Black Friday), no Chromium
/Users/educloud/orquestra/.venv/bin/python tests/black_friday.py           # Black Friday: página, contagem, botões pgBF, pré-página com qu4x7j2d, black/, faixa e o depois do prazo, no Chromium
/Users/educloud/orquestra/.venv/bin/python tests/calculadora.py            # conta, erros, Lead, contato, UTMs e 390px da calculadora, no Chromium
/Users/educloud/orquestra/.venv/bin/python tests/quiz.py                   # quiz: perguntas, Voltar, faixas, contato (Lambda interceptada), plano, eventos e prints, no Chromium
/Users/educloud/orquestra/.venv/bin/python tests/materiais.py              # materiais: hub, bloqueio, cadastro (Lambda interceptada), copiar, Baixar PDF (download e painel do Instagram), checklist, eventos e prints, no Chromium
/Users/educloud/orquestra/.venv/bin/python _catalogo/prints.py             # prints em _catalogo/prints/
/Users/educloud/orquestra/.venv/bin/python _catalogo/pdfs.py               # PDFs dos 6 materiais em materiais/pdf/ (rode quando o texto mudar)
```

Para ver localmente: `python3 -m http.server` na raiz e abra http://localhost:8000/.

`tests/` e `_catalogo/` ficam fora do site publicado (`_config.yml`).
