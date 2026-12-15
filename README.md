# CIPA ELEITA — Gestão 2026/2027 · Grupo QualityMax

Landing page de divulgação do resultado oficial da eleição dos representantes dos
empregados na **CIPA — Gestão 2026/2027** (Grupo QualityMax · UHE Belo Monte | UHE Pimental).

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
| **`fotos/socorro.jpg`** | Foto de perfil — Socorro Moura de Lima (1º · Vice-Presidente) | Repita o upload com o **mesmo nome** |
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
| **`videos/video.mp4`** | Vídeo exibido na seção "Vídeo" | Troque o arquivo, mesmo nome |

### Especificidades técnicas das imagens

- **Retratos (1:1):** retrato quadrado (avatar), ideal acima de **400×400 px**,
  formato JPEG (.jpg). A ficha é exibida num círculo — a foto precisa centralizar a face.
- **Posters (retrato):** ~2:3 (ex.: 1200×1700), JPEG.
- **Posters (paisagem):** 16:10 (ex.: 1600×1000), JPEG.
- Formato e nome exatos (maiúsculas/minúsculas contam — mantenha tudo em minúsculas).
- O vídeo deve ser **MP4, 16:9, muted (sem áudio)** — ele toca automaticamente em quem
  rola até a seção, sem som.

> ⚠️ Se um arquivo faltar, a página continua funcionando: a seção "Vídeo" e a galeria
> mostram imagens/fundos vazios (nunca quebram o layout). Edite os nomes **somente**
> se você também editar o `index.html` para os mesmos caminhos.

---

## Estrutura do repositório

```
.
├── index.html          ← página (o único arquivo de código)
├── vercel.json         ← config do deploy estático (headers, cache)
├── fotos/              ← retratos dos candidatos + posters oficiais
├── docs/               ← PDFs oficiais (atas, ofício, comprovante)
└── videos/
    └── video.mp4       ← vídeo de divulgação (16:9, muted)
```

## Cores e identidade visual

| Token | Hex |
| :--- | :--- |
| Azul Profundo (fundo) | `#0C1B33` |
| Azul Médio (cards) | `#122649` |
| Laranja (titulares/destaque) | `#F0A02D` |
| Verde-água (suplentes) | `#2FA38B` |
| Cinza (não eleitos) | `#8E97A3` |

---

## Requisitos de atualização

Para atualizar **texto** ou **estatísticas** (ex.: nº de votos, nomes em mesa/ranking),
é necessário editar o `index.html` — esse arquivo é único e autocontida.

A publicação via GitHub → push → Vercel cobre as trocas de **fotos, posters e documentos**
sem tocar em nenhum código.

---

Grupo QualityMax · CNPJ 11.362.121/0002-80 (Filial) · Altamira/PA
