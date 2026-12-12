# Instruções do fork — como este pacote entra no PKSM

**Fork:** https://github.com/DarknessMetal7/PKSM
(fork de https://github.com/FlagBrew/PKSM, v10.4.2, GPL-3.0)

Este documento é o passo a passo de como cada arquivo deste pacote entra
no fork. **Nada aqui é enviado ao GitHub automaticamente.**

**Rota escolhida para os scripts (2026-12-12): pasta própria
`scripts-guigo/` na raiz do fork, instalada pelo cartão SD.** Os scripts
embutidos do PKSM vêm do submódulo `external/PKSM-Scripts`, e o upload
pela web do GitHub não cria gitlink nem commita dentro de submódulo —
por isso **não** tentamos colocar os nossos `.c` no submódulo. Em vez
disso, eles sobem como arquivos comuns numa pasta nossa do repositório
e o usuário copia para `/3ds/PKSM/scripts/<jogo>/` no SD, como qualquer
script personalizado. Não precisa clone, não precisa recompilar, e
funciona no PKSM original e no fork. A identidade do fork
(ícone/banner/fundos/UniqueId, seções 3–6) é uma etapa separada e
opcional, feita por upload/edição web dos arquivos do próprio fork;
a compilação, quando houver, é pelo GitHub Actions do fork
(`.github/workflows/`), como no projeto Tomodachi.

> **Atenção:** o fork precisa continuar sendo o PKSM (mesma licença
> GPL-3.0, mesmos créditos ao FlagBrew). Não remova os créditos nem a
> licença. O que muda é a identidade (nome, UniqueId, ícone/banner/
> fundos) e o acréscimo dos scripts de listas.

## 0. Pré-requisitos

- O fork https://github.com/DarknessMetal7/PKSM já criado (ele existe;
  foi criado a partir do FlagBrew/PKSM).
- Este pacote em `~/workspace/pokemon-save-editor-pksmfull/`, já com a
  pasta `scripts-guigo/` preparada (ver seção 2).
- Para a rota dos scripts: **só o upload web do GitHub**. Não precisa
  `git`, clone, submódulo nem compilação.
- Para compilar o fork (etapa separada, seções 3–7): GitHub Actions do
  fork após o upload/edição web, ou localmente devkitARM +
  libctru/citro2d/etc. (ver `docs/api-scripts-pksm.md`, seção 7).

## 1. O que NÃO fazer (o bloqueio do submódulo)

- **Não** tente subir os `.c` para `external/PKSM-Scripts/src/<jogo>/`
  pelo upload web: aquilo é um submódulo (outro repositório,
  FlagBrew/PKSM-Scripts). O upload web não cria gitlink nem commita
  dentro de submódulo — o arquivo ou é recusado ou vira uma pasta
  comum por cima do ponteiro, quebrando a referência do submódulo.
- **Não** copie os `.c` para `assets/romfs/scripts/<jogo>/` esperando
  que virem embutidos: no `make`, o `genScripts.py` apaga e recria
  essa pasta a partir do submódulo, e os nossos arquivos somem.
- **Não** mexa no `.gitmodules` nesta rota. Submódulo só se muda via
  `.gitmodules` (apontando para um fork nosso do PKSM-Scripts), e isso
  é uma rota futura opcional (seção 7), não a de agora.
- **Não** apague nada do fork nem deste pacote: o Guigo decidiu manter
  o Pacote PKSM (2026-12-09).

## 2. Scripts de listas — pasta própria `scripts-guigo/` (rota escolhida)

A pasta já está preparada neste pacote, espelhando os nomes que o PKSM
espera no SD. São **26 arquivos**: `README.md` (instalação e uso, em
pt-BR), `SHA256SUMS.txt` (hashes dos `.c`) e 24 scripts — os 12
scripts-fonte de `scripts/gen6/` e `scripts/gen7/` copiados byte a
byte, duplicados por jogo, porque o PKSM procura o script na pasta do
jogo carregado:

```
scripts-guigo/
├── README.md
├── SHA256SUMS.txt
├── xy/    6 .c Gen 6  (5 competitivos + historia_gen6.c)
├── oras/  6 .c Gen 6  (cópias idênticas às de xy/)
├── sm/    6 .c Gen 7  (5 competitivos + historia_gen7.c)
└── usum/  6 .c Gen 7  (cópias idênticas às de sm/)
```

### Ordem de upload (pasta por pasta, pela web do GitHub)

Na raiz do fork DarknessMetal7/PKSM, **Add file → Upload files**,
nesta ordem (um commit por pasta, ou um commit só arrastando a pasta
`scripts-guigo/` inteira, se a interface aceitar — o resultado final
tem que ser o mesmo):

1. `scripts-guigo/README.md` e `scripts-guigo/SHA256SUMS.txt`
   (cria a pasta e já deixa as instruções visíveis).
2. `scripts-guigo/xy/` — os 6 `.c` da Gen 6.
3. `scripts-guigo/oras/` — os mesmos 6 `.c` da Gen 6.
4. `scripts-guigo/sm/` — os 6 `.c` da Gen 7.
5. `scripts-guigo/usum/` — os mesmos 6 `.c` da Gen 7.
6. `INSTRUCOES_FORK.md` (este arquivo) na raiz do fork — opcional,
   mas recomendado como registro da rota. **Não** suba o `README.md`
   deste pacote por cima do `README.md` do fork (seção 6).

Mensagem de commit sugerida:
`Scripts do Guigo (listas competitiva e historia) em scripts-guigo/, instalacao pelo SD`

### Depois do upload — conferir

- A pasta `scripts-guigo/` aparece na raiz do fork com as 4 subpastas,
  6 `.c` em cada uma (24 no total), mais `README.md` e
  `SHA256SUMS.txt`.
- Nenhum arquivo do submódulo foi tocado: `external/PKSM-Scripts`
  continua sendo só o ponteiro (gitlink) original, e o `.gitmodules`
  não mudou.
- Baixando o ZIP do repositório, os hashes dos `.c` batem com o
  `SHA256SUMS.txt` (`sha256sum -c SHA256SUMS.txt` dentro de
  `scripts-guigo/`).

### Como o usuário instala (resumo — detalhe no `scripts-guigo/README.md`)

Copiar `xy/`, `oras/`, `sm/` e `usum/` para `/3ds/PKSM/scripts/` no
cartão SD, sem renomear nada. No PKSM, com o save carregado:
**Menu Principal → Scripts**, apertar **X** para ver os scripts do SD
(e **Y** se estiver nos universais), escolher o script com **A**,
informar a caixa de destino, confirmar, e **salvar no PKSM** no fim.
Backup no Checkpoint e teste em save descartável primeiro — os
scripts ainda não foram testados em save real.

### Limitação assumida desta rota

Os scripts **não** vão embutidos no `.cia`/`.3dsx`: quem instalar só o
app não vê as listas até copiar a pasta para o SD. Em troca, a rota
não depende de submódulo, não exige recompilar, funciona no PKSM
original e atualiza as listas com um upload comum. Embutir de verdade
exigiria fork próprio do PKSM-Scripts + troca do `.gitmodules` +
teste de build — fica como possibilidade futura (seção 7), sem
promessa de prazo.

## 3. Ícone e banner (identidade do fork — etapa separada e opcional)

> As seções 3–6 **não** são necessárias para os scripts funcionarem:
> a rota `scripts-guigo/` + SD (seção 2) já entrega as listas. Elas só
> entram se formos compilar um `.cia`/`.3dsx` próprio do fork. Nesse
> caso, os arquivos abaixo sobem pela web substituindo os de mesmo
> nome no fork (upload na pasta de destino, confirmando a substituição
> — nunca apagando antes).

| Arquivo deste pacote | Destino no fork | Tamanho |
|---|---|---|
| `assets/icon.png` | `assets/icon.png` | 48×48 |
| `assets/banner.png` | `assets/banner.png` | 256×128 |

- `assets/icon.png` vira o ícone do SMDH (`.3dsx`) e do `.cia`.
- `assets/banner.png` vira o banner do CIA (junto com `assets/audio.wav`,
  que **não** é trocado aqui — o som do banner continua o original; a
  fase de música/efeitos é futura).
- Confira as dimensões antes de subir: ícone 48×48, banner 256×128.
- Os `assets/banner-antes-*.png` são versões antigas guardadas como
  histórico — **não** sobem para o fork.

## 4. Fundos da UI (top.png / bottom.png)

O PKSM **não tem sistema de temas**. O fundo que aparece em quase todas
as telas são dois PNGs compilados no atlas `ui_sheet.t3s`:

| Arquivo deste pacote | Destino no fork | Tamanho |
|---|---|---|
| `assets/top.png` | `assets/gfx/ui/bg_style_top.png` | 400×240 |
| `assets/bottom.png` | `assets/gfx/ui/bg_style_bottom.png` | 320×240 |

- O novo fundo aparece em **todas** as telas do app, não só numa tela de
  listas. É o máximo que o fork permite sem mexer no código de desenho.
- Não apague os arquivos `bg_top_greyscale.png` /
  `bg_bottom_greyscale.png` (variantes em cinza usadas em outros
  contextos).
- Depois da troca, o `make` recompila o atlas sozinho (alvo
  `ROMFS_GFXFILES` no `3ds/Makefile`).

## 5. Identidade do fork (OBRIGATÓRIO se compilar — UniqueId e Product Code)

Se o fork mantiver o UniqueId do PKSM original, o CIA do nosso editor
vai **colidir** com o PKSM original instalado (mesmo título no Menu HOME,
mesmo extdata). Trocar é obrigatório **antes de qualquer build próprio**
(os scripts pelo SD não mudam identidade nenhuma e não precisam disto).

Editar pela web, no arquivo `3ds/Makefile` do fork:

```make
UNIQUE_ID    := 0xFF403        # era 0xEC100 (PKSM original)
PRODUCT_CODE := CTR-HB-PKSE    # era CTR-HB-PKSM
```

- `0xFF403` foi escolhido por estar livre: `0xFF3FE` é a Pokédex 3DS
  Edition, `0xFF3FF` é o Tomodachi Life Save Editor, `0xFF400` é o
  Pokémon Save Editor standalone (V2), `0xFF401` é o Pokémon
  Comparator e `0xFF402` é o Pokémon Cloner. **Atenção:** uma versão
  anterior destas instruções dizia `0xFF401`, mas esse ID já é do
  Comparator — usar `0xFF401` aqui faria o CIA do fork colidir com o
  do Comparator no Menu HOME. Confira que nenhum outro projeto seu usa
  `0xFF403` antes de compilar.
- O `UNIQUE_ID` alimenta o `assets/app.rsf` (`UniqueId:
  $(APP_UNIQUE_ID)`) — não edite o RSF à mão.

Editar pela web, no arquivo `Makefile` (raiz) do fork:

```make
PKSM_TITLE       := Pokemon Save Editor   # era: PKSM
PKSM_DESCRIPTION := Editor de saves Pokemon com listas competitiva e historia
PKSM_AUTHOR      := DarknessMetal7        # era: FlagBrew
```

(Mantenha `VERSION_MAJOR/MINOR/MICRO := 10/4/2` — é a versão do PKSM
base; se o fork ganhar versão própria, documente no README do fork.)

## 6. README do fork (créditos)

No `README.md` do fork, manter os créditos ao FlagBrew, a licença
GPL-3.0 e a seção de "Building" original — **não** substituir pelo
README deste pacote. Só acrescentar, no fim ou logo após a introdução,
uma seção como esta (editar pela web):

```markdown
## Scripts do Guigo (listas competitiva e história)

Este fork acrescenta, na pasta `scripts-guigo/`, scripts picoC com as
listas competitiva (5 variações por espécie) e de história do Pokémon
Save Editor, por DarknessMetal7. Eles não vão embutidos no app:
instale copiando `scripts-guigo/xy/`, `oras/`, `sm/` e `usum/` para
`/3ds/PKSM/scripts/` no cartão SD — instruções completas em
`scripts-guigo/README.md`. O PKSM é © FlagBrew, GPL-3.0; este fork
mantém a licença e os créditos.
```

## 7. Compilar (só se fizermos build próprio) e rota futura de embutir

- Com a rota `scripts-guigo/`, compilar **não** é necessário para usar
  as listas. Se um dia compilarmos o fork (identidade das seções 3–6),
  o caminho é o GitHub Actions do fork após os uploads/edições web, ou
  localmente `make all` (gera `.3dsx` + `.smdh` e, com
  3dstool/bannertool/makerom, o `.cia`).
- Atenção: `make all` / `make release` embutem os scripts **do
  submódulo** `external/PKSM-Scripts` no RomFS — os de
  `scripts-guigo/` **não** entram no build, continuam sendo
  instalados pelo SD. `make no-scripts` compila sem scripts embutidos.
- **Rota futura opcional para embutir de verdade:** criar um fork
  próprio do PKSM-Scripts com os nossos `.c` em `src/xy/`, `src/oras/`,
  `src/sm/` e `src/usum/`, e apontar o submódulo para ele editando
  **só o `.gitmodules`** do fork (submódulo se muda via `.gitmodules`,
  nunca criando gitlink pelo upload web). Isso exige conferir se o
  ponteiro do submódulo acompanha e testar o build no Actions antes
  de considerar pronto — não foi feito nem testado nesta etapa.

## 8. Checklist final

Rota dos scripts (seção 2) — o que esta etapa entrega:

- [ ] `scripts-guigo/README.md` e `scripts-guigo/SHA256SUMS.txt` na
      raiz do fork.
- [ ] `scripts-guigo/xy/` e `scripts-guigo/oras/` com os 6 `.c` da
      Gen 6 cada; `scripts-guigo/sm/` e `scripts-guigo/usum/` com os
      6 `.c` da Gen 7 cada (24 no total).
- [ ] Submódulo intocado: `external/PKSM-Scripts` continua o ponteiro
      original e o `.gitmodules` não mudou.
- [ ] Hashes conferidos contra o `SHA256SUMS.txt` após o upload.
- [ ] Seção "Scripts do Guigo" acrescentada ao README do fork, com
      créditos FlagBrew + GPL-3.0 mantidos (seção 6).
- [ ] Teste no 3DS (Guigo): backup no Checkpoint, save descartável,
      copiar as pastas para `/3ds/PKSM/scripts/`, abrir Scripts,
      apertar **X** (scripts do SD), rodar
      `competitiva_gen6_v1_fisico.c` numa caixa vazia, conferir os
      Pokémon injetados, salvar pelo PKSM e reabrir o save.

Só se formos compilar build próprio (seções 3–7):

- [ ] `assets/icon.png` (48×48) e `assets/banner.png` (256×128) trocados.
- [ ] `assets/gfx/ui/bg_style_top.png` (400×240) e
      `bg_style_bottom.png` (320×240) trocados.
- [ ] `UNIQUE_ID := 0xFF403` e `PRODUCT_CODE := CTR-HB-PKSE` no
      `3ds/Makefile`.
- [ ] `PKSM_TITLE` / `PKSM_DESCRIPTION` / `PKSM_AUTHOR` atualizados no
      `Makefile` raiz.
- [ ] Build do GitHub Actions verde; artefato baixado.
- [ ] O nome antigo anterior à renomeação não aparece em nenhum arquivo
      novo (o nome é **DarknessMetal7** — ver `docs/nome-github.md`).

## O que NÃO vai para o fork

- `data/*.csv`, `referencia/*.csv`, `scripts/gen6/`, `scripts/gen7/`,
  `scripts/gerar_listas.py` e `scripts/gerar_bottom.py`: são a fonte e
  as ferramentas de **construção** das listas, não fazem parte do app.
  Ficam neste pacote (que é o "código fonte" das listas). Se um dia as
  listas forem atualizadas, regenera-se aqui, copiam-se os `.c` novos
  para as duas pastas de cada geração em `scripts-guigo/` (xy+oras ou
  sm+usum), regenera-se o `SHA256SUMS.txt` e sobe-se de novo pela web.
- `assets/banner-antes-*.png`: versões antigas do banner, só histórico.
- `README.md` deste pacote: **não** substitui o README do fork
  (seção 6) — ele descreve o pacote, não o app.
- `docs/api-scripts-pksm.md` e `docs/nome-github.md`: documentação de
  pesquisa/registro; podem ir para o fork como referência (opcional),
  mas não são necessárias para nada funcionar.
