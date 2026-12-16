# CIPA ELEITA — Gestão 2026/2027 · Grupo QualityMax

Landing page de divulgação do resultado oficial da eleição dos representantes dos
empregados na **CIPA — Gestão 2026/2027** (Grupo QualityMax · Segurança Serviços e Facilities).

**Somente HTML + CSS + JS inline. Sem build. Sem CDNs. Sem dependências externas.**

---

## Como funciona o deploy

O site é um **site estático**: os arquivos desta pasta são servidos em `/` na Vercel.

1. Suba este projeto para um repositório no **GitHub** (na pasta `main`/`master`).
2. Importe o repositório na **[Vercel](https://vercel.com)** (Add New → Project → Import).
   A Vercel detecta a pasta como site estático automaticamente — **não precisa de build command**.
3. Pronto. Qualquer commit na branch principal republica o site automaticamente.

> Sem framework, sem config de build. O único arquivo de configuração é `vercel.json`
> (cookies, cache no-cache e headers de segurança).

---

## Estrutura e onde atualizar cada coisa

Tudo é atualizado **apenas reupando o arquivo em cada pasta** no GitHub.
O código **não precisa ser editado**: os nomes dos arquivos são fixos e funcionam como chaves.

| Arquivo | O que é | Como atualizar |
| :--- | :--- | :--- |
| **`fotos/logo.webp`** | Logotipo oficial QUALITYMAX (white chip no header/footer) | Troque o arquivo, mesmo nome |
| **`fotos/socorro.jpg`** | Foto de perfil — Socorro Moura de Lima (1º · Vice-Presidente) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-fernanda-cozeli.jpg`** | Foto de perfil — Fernanda Cozeli Dias (Presidente — titular · indicada pelo empregador) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-brenda-jayne.jpg`** | Foto de perfil — Brenda Jayne Lima de Farias (Titular · 1º indicado) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-marcus-vinicius.jpg`** | Foto de perfil — Marcus Vinicius Souza Mendes (Titular · 2º indicado) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-fabio-sergio.jpg`** | Foto de perfil — Fábio Sérgio Barbosa dos Santos (Titular · 3º indicado) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-fernanda-teixeira.jpg`** | Foto de perfil — Fernanda Teixeira de Araújo (Suplente · 4º indicado · 2ª secretária) | Repita o upload com o **mesmo nome** |
| **`fotos/indicado-thalisson-danilo.jpg`** | Foto de perfil — Thalisson Danilo Moraes e Silva (Suplente · 5º indicado · 1º secretário) | Repita o upload com o **mesmo nome** |
| **`fotos/bruno.jpg`** | Foto de perfil — Bruno Miranda da Silva (2º · Titular) | Repita o upload com o **mesmo nome** |
| **`fotos/alirio.jpg`** | Foto de perfil — Alirio Oliveira Lima (3º · Titular) | Repita o upload com o **mesmo nome** |
| **`fotos/alzenir.jpg`** | Foto de perfil — Alzenir Lima da Silva (4º · Titular) | Repita o upload com o **mesmo nome** |
| **`fotos/josenilda.jpg`** | Foto de perfil — Josenilda da Silva Santos Carvalho (5º · Suplente) | Repita o upload com o **mesmo nome** |
| **`fotos/felipe.jpg`** | Foto de perfil — Felipe Campos Rocha (6º · Suplente) | Repita o upload com o **mesmo nome** |
| **`fotos/rubens.jpg`** | Foto de perfil — Rubens da Silva Ianhellas (7º · não eleito) | Repita o upload com o **mesmo nome** |
| **`fotos/paulo.jpg`** | Foto de perfil — Paulo Sergio (8º · não eleito) | Repita o upload com o **mesmo nome** |
| **`fotos/resultado-retrato.jpg`** | Poster do **Resultado** (formato retrato) — galeria | Troque o arquivo, mesmo nome |
| **`fotos/resultado-paisagem.jpg`** | Poster do **Resultado** (formato paisagem) — galeria + lombada do vídeo | Troque o arquivo, mesmo nome |
| **`fotos/ranking-retrato.jpg`** | Poster do **Ranking** (formato retrato) — galeria | Troque o arquivo, mesmo nome |
| **`fotos/ranking-paisagem.jpg`** | Poster do **Ranking** (formato paisagem) — galeria | Troque o arquivo, mesmo nome |
| **`docs/ata-posse.pdf`** | Ata de Posse da CIPA — **Nº 14/2026** | Troque o PDF, mesmo nome |
| **`docs/ata-apuracao.pdf`** | Ata de Apuração extraordinária — **Nº 13/2026** | Troque o PDF, mesmo nome |
| **`docs/oficio-sinelpa.pdf`** | Ofício ao SINELPA — **Nº 73/2026** (prorrogação da votação) | Troque o PDF, mesmo nome |
| **`docs/comprovante-entrega.pdf`** | Comprovante de entrega da Ata de Apuração (Nº 13/2026) | Troque o PDF, mesmo nome |

### Após a assinatura das atas

Quando os documentos forem reapresentados com as assinaturas, troque **os mesmos
arquivos** em `docs/` (mesmos nomes) — a página, os cards de download e o rodapé
vão passar a servir as versões atualizadas automaticamente. A pasta é a única fonte
do site: não é preciso editar o `index.html`, nem os PDFs enviados de volta são
referenciados em outro lugar.
| **`docs/treinamento-cipa-completo.pdf`** | Material de apoio — deck do treinamento CIPA (22 slides, PDF) | Troque o PDF, mesmo nome |
| **`docs/ata-treinamento.pdf`** | Ata de Treinamento Online (EAD) — **Nº 15/2026** · 16/12/2026 · 8h | Troque o PDF, mesmo nome |
| **`videos/treinamento-gravacao.url`** | Gravação do treinamento online (EAD) — seção "Treinamento". Arquivo de **1 linha** com o link do vídeo (YouTube/Vimeo/Loom ou URL de embed). Até ser publicado, o site mostra um placeholder. | Crie/substitua o arquivo com o mesmo nome (texto simples). O embed é relativo ao site — precisa do site publicado (Vercel) ou de `python3 -m http.server` local |
| **`videos/video.mp4`** | Vídeo exibido na seção "Vídeo" | Troque o arquivo, mesmo nome |

### Especificidades técnicas das imagens

- **Retratos (1:1):** retrato quadrado (avatar), ideal acima de **400×400 px**,
  formato JPEG (.jpg). A ficha é exibida num círculo — a foto precisa centralizar a face.
- **Posters (retrato):** ~2:3 (ex.: 1200×1700), JPEG.
- **Posters (paisagem):** 16:10 (ex.: 1600×1000), JPEG.
- Formato e nome exatos:
  - fotos dos **eleitos**: `fotos/<nome>.jpg` (`socorro.jpg`, `bruno.jpg`, `alirio.jpg`, `alzenir.jpg`, `josenilda.jpg`, `felipe.jpg`, `rubens.jpg`, `paulo.jpg`)
  - fotos dos **06 indicados pelo empregador**: `fotos/indicado-<nome>.jpg` (`indicado-fernanda-cozeli.jpg`, `indicado-brenda-jayne.jpg`, `indicado-marcus-vinicius.jpg`, `indicado-fabio-sergio.jpg`, `indicado-fernanda-teixeira.jpg`, `indicado-thalisson-danilo.jpg`)

  Enquanto o arquivo não existir, o avatar mostra iniciais (`SM`, `FC`, `BJ`…) num anel tracejado — a página nunca quebra.

- Nomes em minúsculas, com underscore, sem acentos nem espaços.
- O vídeo deve ser **MP4, 16:9, muted (sem áudio)** — ele toca automaticamente em quem
  rola até a seção, sem som.

> ⚠️ Se um arquivo faltar, a página continua funcionando: a seção "Vídeo" e a galeria
> mostram imagens/fundos vazios (nunca quebram o layout). Edite os nomes **somente**
> se você também editar o `index.html` para os mesmos caminhos.
>
> **Vídeo da gravação do treinamento:** a gravação é hospedada fora do
> repositório (YouTube/Vimeo/Loom) — ela pode ter centenas de MB e não pode
> entrar no GitHub/Vercel como arquivo estático. Publique, portanto, um
> arquivo de texto `videos/treinamento-gravacao.url` contendo a URL do vídeo.
> O site converte URLs de visualização (`/watch?v=`, `youtu.be`, `/shorts/`,
> `/share/`) em URLs de embed automaticamente. O embed requer o site hospedado
> (http/https) — no preview local `file://` o fallback permanece visível.

---

## Estrutura do repositório

```
.
├── index.html          ← página (o único arquivo de código)
├── vercel.json         ← config do deploy estático (headers, cache)
├── fotos/              ← retratos dos candidatos + posters oficiais
├── docs/               ← PDFs oficiais (atas, ofício, comprovante, ata do treinamento + deck)
└── videos/
    ├── video.mp4       ← vídeo de divulgação (16:9, muted)
    └── treinamento-gravacao.url  ← link da gravação do treinamento (1 linha; placeholder até ser publicado)
```

## Cores e identidade visual

| Token | Hex |
| :--- | :--- |
| Verde Profundo (fundo) | `#0D1F2C` |
| Verde-carvão (cards) | `#152B3C` |
| Verde CIPA (titulares/destaque) | `#19B25C` |
| Verde-água (suplentes) | `#2FA38B` |
| Cinza (não eleitos) | `#8E97A3` |

> A identidade visual segue o poster oficial da CIPA (verde CIPA + azul-petróleo + branco):
> favicon = cruz CIPA em círculo verde; logo = selo QUALITYMAX two-tone
> (white "QUALITY" + verde-claro "MAX").

---

## Requisitos de atualização

Para atualizar **texto** ou **estatísticas** (ex.: nº de votos, nomes em mesa/ranking),
é necessário editar o `index.html` — esse arquivo é único e autocontida.

A publicação via GitHub → push → Vercel cobre as trocas de **fotos, posters e documentos**
sem tocar em nenhum código.

---

Grupo QualityMax · CNPJ 11.362.121/0002-80 (Filial) · Altamira/PA
