# Douglas Viegas · Poderosíssimo Ninja — Linkbio (v4)

Landing page **linkbio** (versão reduzida) do Douglas Viegas, para uso em link na bio
e campanhas. Site 100% estático (HTML + CSS + JS), pronto para **Vercel + GitHub**.

Segue o mesmo formato das linkbios do **Gabriel Carneiro** e do **Murilo Rosa**:
mesma estrutura visual, mesmo sistema de componentes, reidentificado com a marca
do Douglas.

---

## Formulário (Leadlovers — CRM conectado)

`mid` **681453** (conta Polo) · `fid` **77562** (formulário do Douglas Viegas).

Os três pedaços do código oficial estão no lugar:

| pedaço | onde |
|---|---|
| CSS do design (`form001.css` + Roboto) | `<head>` do `index.html` |
| `<form class="llform001">` | dentro do `.form-card` |
| `capture.js` | antes do `</body>` |

**Não alterar** `action`, `method`, os `id`/`name` dos campos nem os `<input hidden>`:
é por eles que o `capture.js` entrega o lead no CRM.

| campo | id / name | obrigatório |
|---|---|---|
| Nome | `llfield89894` | sim |
| E-mail profissional | `llfield89892` | sim |
| Telefone com DDD | `llfield89893` | sim |
| Por que esse palestrante? | `llfield89891` | não |

Ajustes feitos em cima do código oficial (mesmo padrão das outras LPs da Polo):

- **Ordem dos campos** trocada para nome → e-mail → telefone → mensagem. O CRM casa
  pelo `id`, não pela ordem no DOM.
- Os **`<label>`** continuam no DOM (leitor de tela + o `for` que o `capture.js` usa)
  e somem da tela via `.llform001 label` no `styles.css` — o design do card usa placeholder.
- Botão de envio com rótulo on-brand (“Contratar Douglas Viegas”) em vez de “Enviar”.
- Mensagens de validação no vermelho da marca (`--red`).
- O `js/main.js` intercepta o XHR do `capture.js` e, no sucesso, redireciona para
  `obrigado.html` em vez da URL padrão do painel.

**Campo que não entrou:** as outras LPs têm um “Nome da empresa ou do evento”
(`llfield89921`). O formulário 77562 não inclui esse campo, então ele foi retirado
daqui — se quiserem capturar isso, é preciso adicionar o campo no painel primeiro.

---

## Seções (nesta ordem)

1. **Hero** — “A dose de protagonismo que seu evento precisa”, persona + nome, foto
   principal, **card flutuante com o logo**, card de credencial e faixa de 4 números
2. **Formulário** (integrado ao Leadlovers)
3. **Temas abordados** (chips)
4. **A palestra** — layout claro: título + contexto + citação à esquerda, **player de vídeo** à direita
5. **Carrossel de fotos** (com CTA “Quero essa virada de chave no meu time”) + lightbox
6. **Frase de fechamento** (com os botões de rede)
7. **Footer**

`obrigado.html` — página de confirmação com CTA de WhatsApp.

## Diferenças em relação a uma LP completa

- Header sem menu de navegação (apenas logo + botão “Solicitar proposta”).
- Sem as seções: método, o palestrante, diferenciais, impacto, formatos, reconhecimento/mídia e FAQ.
- Na seção “A palestra” não há cards: entra o **player do vídeo** (click-to-play).

## Identidade visual

Estrutura e componentes idênticos ao modelo. O que muda é a paleta e o display:

| token | valor | origem |
|---|---|---|
| `--dark` | `#17100C` | marrom-preto quente |
| `--orange` | `#F1592A` | laranja do logo — acento vivo sobre escuro |
| `--flame` | `#C43A18` | laranja queimado, legível sobre claro (5,3:1 no branco) |
| `--red` | `#EE4035` | vermelho do logo |
| `--paper-alt` | `#F8F3EF` | papel com calor |

- **Fonte:** Articulat CF (fonte da marca Polo), em `assets/fonts/`.
- **Display/H1:** Articulat CF **Heavy**, caixa alta e leading fechado — a mesma
  cara das artes do Douglas (no Murilo esse papel era da serifada Misky).
- **CTA primário:** pílula **laranja com texto escuro** (`.btn-orange`) — 5,7:1,
  o maior contraste do sistema, coerente com a persona.
- **Logo dele** (`assets/img/logos/douglas-ninja.png`) no menu, em card flutuante
  no hero (com parallax de mouse) e no footer. Também é o favicon.

## Redes sociais do Douglas

Só as **duas contas confirmadas** — que são exatamente as que o kit destaca:

| rede | link | onde conferi |
|---|---|---|
| Instagram | `instagram.com/douglasviegas` | conta se chama “Douglas Viegas - Poderosíssimo Ninja” |
| YouTube | `youtube.com/@nuncamexa` | handle resolve para o canal “Nunca Mexa” |

Aparecem em 2 pontos do `index.html` (frase de fechamento e footer) e no
`obrigado.html`. **Não** ficam no hero — saíram na v3 para enxugar o topo.

**Não** inclui TikTok/LinkedIn/Facebook: não achei conta oficial confirmada.
Se existirem, é só duplicar um `.social-pill`.

## Conteúdo — de onde veio

Tudo extraído de `../_base`:

- **Copy, números e citações:** `Palestra Kit - Douglas Viegas.pdf`
- **Nome da palestra e persona:** `Douglas Viegas - Folder/*.png`
- **Vídeo:** `https://www.youtube.com/watch?v=VCryCCbt2vE` (link do kit, pág. 7) → embed `VCryCCbt2vE`
- **Fotos:** `MELHORES FOTOS/` e `Fotos/`, recortadas e otimizadas (~1,2 MB no total)

| arquivo | origem |
|---|---|
| `hero.jpg` | `MELHORES FOTOS/A7307526.JPG` (luz quente, casa com a paleta) |
| `obrigado.jpg` | `Fotos/2R6A3868-Editar.jpeg` |
| `thumb-palestra.jpg` | `MELHORES FOTOS/DSC00062.JPG` (tela com o nome dele) |
| `palco-01` … `palco-10` | seleção de `MELHORES FOTOS/` e `Fotos/` |
| `logos/douglas-ninja.png` | `Logo - Douglas Viegas.png` (aparado, 512px, alpha) |

## Deploy no Vercel

Suba **esta pasta** como projeto estático — Framework Preset: **Other**, sem build
command, sem output directory.

O repositório remoto já está configurado: `polotrafego/lp-douglasviegas-linkbio`.

```bash
git add . && git commit -m "feat: LP linkbio Douglas Viegas" && git push -u origin main
```

## Pendências / a confirmar

- [ ] **Envio real do formulário não foi testado de ponta a ponta.** O wiring está
      verificado (o `capture.js` carrega, valida os 3 campos obrigatórios e não
      dispara POST com o form vazio), mas um envio de verdade cria um lead real no
      CRM — então ficou para vocês fazerem com um dado de teste, conferindo que o
      lead cai no Leadlovers e que a página vai para o `obrigado.html`.
- [ ] **WhatsApp do `obrigado.html`:** usa `5512982506250`, o contato do kit. Confirmar
      se é o número de atendimento correto para esse palestrante.
- [ ] **Números do hero:** `+100 mi` de views, `+500 mil` inscritos no “Nunca Mexa” e
      `+3 mi` no Instagram vêm do kit (2025). Vale atualizar se houver dado mais novo.
- [ ] Depoimentos em vídeo (`_base/DEPOIMENTOS/`, 4 arquivos) não entraram — a linkbio
      não tem seção de prova social. Ficam disponíveis para a LP completa.
- [ ] **Deputado federal:** o Douglas assumiu uma vaga na Câmara dos Deputados em
      2023 (“Poderosíssimo Ninja”). O kit da Polo não menciona isso e a LP também
      não — decisão de posicionamento que fica com vocês, não com a página.
- [ ] Redes além de Instagram e YouTube: se houver TikTok/LinkedIn oficiais, me passa
      que eu ligo (ver seção “Redes sociais do Douglas”).
