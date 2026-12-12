# Scripts do Guigo para o PKSM — listas competitiva e história

Scripts picoC (`.c`) do Pokémon Save Editor (pksmfull), por
**DarknessMetal7**, para usar dentro do PKSM nos jogos de 3DS de
Gen 6 e Gen 7.

> **Por que esta pasta existe:** os scripts embutidos do PKSM vêm do
> submódulo `external/PKSM-Scripts`. Como o upload pela web do GitHub
> não cria gitlink nem commita dentro de submódulo, os scripts do
> Guigo ficam nesta pasta própria do repositório, `scripts-guigo/`,
> sem tocar no submódulo. Eles **não** entram automaticamente no
> `.cia`/`.3dsx` compilado: são instalados copiando para o cartão SD,
> como qualquer script personalizado do PKSM. Não precisa recompilar
> nada e funciona tanto no PKSM original quanto no fork.

## Créditos e licença

- **PKSM**: © FlagBrew, licenciado sob **GPL-3.0** (com Termos
  Adicionais 7.b e 7.c). Repositório original:
  https://github.com/FlagBrew/PKSM
- **PKSM-Core**: FlagBrew, GPL-3.0.
- **Listas e scripts desta pasta**: DarknessMetal7, também GPL-3.0.
- Fork: https://github.com/DarknessMetal7/PKSM

Não remova os créditos ao FlagBrew nem a licença GPL-3.0.

## O que tem aqui

As subpastas têm **exatamente os nomes que o PKSM espera no SD**
(`xy`, `oras`, `sm`, `usum`). Cada uma tem 6 scripts: 5 competitivos
(uma variação por papel) + 1 de história.

| Pasta | Jogos | Scripts |
|---|---|---|
| `xy/` | Pokémon X e Y | 5 competitivos Gen 6 + `historia_gen6.c` |
| `oras/` | Pokémon Omega Ruby e Alpha Sapphire | os mesmos 6 da Gen 6 |
| `sm/` | Pokémon Sun e Moon | 5 competitivos Gen 7 + `historia_gen7.c` |
| `usum/` | Pokémon Ultra Sun e Ultra Moon | os mesmos 6 da Gen 7 |

As 5 variações competitivas são:

| Arquivo | Variação |
|---|---|
| `competitiva_gen6_v1_fisico.c` / `competitiva_gen7_v1_fisico.c` | 1 — Atacante Físico |
| `competitiva_gen6_v2_especial.c` / `competitiva_gen7_v2_especial.c` | 2 — Atacante Especial |
| `competitiva_gen6_v3_defensor.c` / `competitiva_gen7_v3_defensor.c` | 3 — Defensor |
| `competitiva_gen6_v4_suporte.c` / `competitiva_gen7_v4_suporte.c` | 4 — Suporte |
| `competitiva_gen6_v5_setup.c` / `competitiva_gen7_v5_setup.c` | 5 — Setup |
| `historia_gen6.c` / `historia_gen7.c` | Lista de história / pós-game |

Os arquivos de `xy/` e `oras/` são cópias idênticas entre si (Gen 6),
e os de `sm/` e `usum/` também (Gen 7) — o PKSM procura o script na
pasta do jogo carregado, por isso cada jogo precisa da sua cópia.
Os hashes SHA-256 de todos os `.c` estão em `SHA256SUMS.txt`, para
conferir se a cópia chegou íntegra.

## Como instalar no cartão SD

1. Baixe esta pasta do repositório (botão **Code → Download ZIP** no
   GitHub e extraia, ou baixe os arquivos um a um).
2. No cartão SD do 3DS, abra (ou crie) a pasta:

   ```
   /3ds/PKSM/scripts/
   ```

3. Copie as quatro subpastas para dentro dela, **mantendo os nomes**:

   ```
   /3ds/PKSM/scripts/xy/     (6 arquivos .c)
   /3ds/PKSM/scripts/oras/   (6 arquivos .c)
   /3ds/PKSM/scripts/sm/     (6 arquivos .c)
   /3ds/PKSM/scripts/usum/   (6 arquivos .c)
   ```

   Se as pastas já existirem (scripts oficiais ou seus), copie só os
   `.c` para dentro delas — não apague os outros scripts. Só precisa
   copiar as pastas dos jogos que você tem, mas copiar as quatro não
   faz mal.
4. **Não renomeie** os arquivos `.c` e não mude a extensão. O nome do
   arquivo é o que aparece na tela de Scripts do PKSM.
5. Devolva o SD ao 3DS. Pronto — não precisa instalar `.cia` novo
   nem recompilar o PKSM.

## Como usar dentro do PKSM

> **Segurança primeiro:** faça backup do save no Checkpoint e teste
> primeiro num save descartável, nunca direto no save principal.

1. Abra o PKSM e **carregue o save** do jogo (X/Y, OR/AS, Sun/Moon
   ou Ultra Sun/Ultra Moon).
2. Vá em **Menu Principal → Scripts**.
3. Aperte **X** para alternar dos scripts embutidos para os
   **scripts do SD** (é lá que os desta pasta aparecem). Se estiver
   vendo scripts universais, aperte **Y** para voltar aos scripts do
   jogo carregado.
4. Escolha o script (ex.: `competitiva_gen6_v1_fisico.c` ou
   `historia_gen6.c`) e aperte **A**.
5. O script pergunta a **caixa de destino** (1–25 na Gen 6, 1–27 na
   Gen 7). Cada caixa recebe 30 Pokémon, em ordem de Dex (caixa 1 =
   #1–#30, caixa 2 = #31–#60, e assim por diante; a última caixa tem
   menos). Para a lista inteira, rode o script uma vez por caixa,
   mudando a caixa de destino.
6. Confirme com **A**. **Tire os Pokémon importantes da caixa de
   destino antes**: o script sobrescreve os slots que ele preenche
   (não apaga o resto do save, mas o conteúdo anterior daqueles
   slots se perde).
7. Aguarde terminar. No final, o script avisa quantos foram
   injetados e quantos foram pulados.
8. **Salve o jogo no PKSM** (botão de salvar). O script edita o save
   em memória; sem salvar, nada é gravado.

Cada script só funciona na sua geração: um script Gen 6 num save de
Sun/Moon (ou o contrário) recusa com mensagem clara e não escreve
nada.

## Regra de vitrine (o que não existe no jogo não injeta)

Antes de injetar cada build, o script confere com
`sav_check_value()` (função oficial do PKSM) se a espécie, os 4
golpes, o item e a habilidade existem no jogo carregado. Se algo
não existir, aquele Pokémon é **pulado sem escrever nada no save**
e contado como vitrine no aviso final. Espécies de Gen 8/9
(#808–#1025) ficam só nas listas em CSV do pacote, para consulta —
nenhum script daqui as injeta no 3DS.

## Limitações honestas

- **Ainda não testado em save real nem no 3DS.** Os scripts seguem a
  API verificada no código-fonte do PKSM e o padrão dos scripts
  oficiais, mas só o teste no console confirma. Por isso: backup do
  Checkpoint + save descartável primeiro.
- **Builds gerados não são learnset real.** Dos builds das listas,
  30 competitivos + 30 de história são curados (revisados); o resto
  é gerado por modelo a partir de tipo/papel e vem marcado
  `[gerado]` no script. Um build gerado pode trazer um golpe que a
  espécie não aprende de verdade — o PKSM injeta mesmo assim (ele
  não valida learnset), então funciona no jogo, mas não é "legal"
  no sentido estrito. Revise antes de usar em torneio.
- **Estes scripts não mudam a identidade do app.** Instalar pelo SD
  não altera nome, ícone, banner nem UniqueId. A identidade do fork
  (incluindo `UNIQUE_ID 0xFF403`) é uma etapa separada, descrita no
  `INSTRUCOES_FORK.md` do pacote.

## Manutenção (para quem atualiza as listas)

Os 12 scripts-fonte vivem no pacote pksmfull, em `scripts/gen6/` e
`scripts/gen7/`, gerados por `scripts/gerar_listas.py` a partir dos
CSVs de `data/`. Esta pasta guarda **cópias byte a byte** deles,
duplicadas por jogo. Ao atualizar uma lista:

1. Regenere os scripts no pacote (nunca edite os `.c` à mão aqui).
2. Substitua as duas cópias de cada geração (`xy/` + `oras/` para
   Gen 6; `sm/` + `usum/` para Gen 7) — as duas precisam continuar
   idênticas.
3. Regenere o `SHA256SUMS.txt` e confira os hashes antes de subir.
