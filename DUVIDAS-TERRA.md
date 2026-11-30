# *Os comedores de terra* (mi_trans_terra) — revisão de fechamento

**Estado em 5 ago. 2026:** sete emendas aplicadas e **staged** (só os `.tex`; o
commit é do Luan). Compila igual ao `HEAD` — 80 pp, zero `Missing character`, os
mesmos 16 overfull/underfull. Restam **oito pontos de decisão**, e um deles é
grande: o nome do irmão de Omawë alterna entre **Yoahiwë** e **Yoasiwë** no livro
inteiro, às vezes no mesmo parágrafo.

Não versiona `LIVRO.pdf`. Rodar `make` depois do commit.

---

## 1. Emendas aplicadas (staged)

| # | Onde | Antes → depois | Por quê |
|---|------|----------------|---------|
| 1.1 | `TEXTO.tex:933` | "hii hi kɨ mai **--** e kuma" → "**---** e kuma" | travessão de fala com dois hifens: imprime meia-risca no lugar da risca |
| 1.2 | `TEXTO.tex:955` | "pei wa waku ha **--** e kuma" → "**---**" | idem |
| 1.3 | `TEXTO.tex:1328` | "e pë kutoma. **--** *Aë, aë…*" → "**---**" | idem |
| 1.4 | `TEXTO.tex:1046` | "O jorro caiu lá, bem **em baixo**" → "bem **embaixo**" | o advérbio é palavra única; o livro já grafa "embaixo" nas l. 32 e 1036 |
| 1.5 | `TEXTO.tex:1059` | "lá **em baixo**" → "lá **embaixo**" | idem |
| 1.6 | `FEITO.tex:44` | "*Diccionario **enciclopedico***" → "***enciclopédico***" | o espanhol exige o acento. **A mesma emenda entrou nos quatro yanomami** — o `FEITO.tex` é o mesmo arquivo nos quatro |
| 1.7 | `FEITO.tex:54` e `PRETAS.tex:3` | "de uso dos **y**anomami" → "dos **Y**anomami"; "organizado pela Hutukara … e **o** \\textsc{isa}" → "e **pelo** \\textsc{isa}" | substantivo pede maiúscula; e faltava repetir a preposição. **Também aplicadas nos quatro** |

Os três travessões de dois hifens eram, com os do noite, os **únicos da coleção
inteira** — varri os dez livros.

---

## 1b. Segunda rodada — decisões que o Luan mandou aplicar (05/08)

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.8 | `TEXTO.tex:526` | "**Seus** dois irmãos Yoahiwë e Omawë correram" → "**Os** dois irmãos, Yoahiwë e Omawë, correram" |
| 1.9 | `TEXTO.tex:673` | "se chamava Hëɨmɨriwë, Anambé-Azul**,** queria se transformar" → "**, e** queria se transformar" (assíndeto) |
| 1.10 | `TEXTO.tex:675` | "Omawë, Saíra-Paraíso, bonito**,** para conseguir pegar" → "bonito**.** **P**ara conseguir pegar" (duas orações emendadas por vírgula) |
| 1.11 | `TEXTO.tex:1160` | `\textit{napë.}` → `\textit{napë}.` (o ponto saiu do itálico) |
| 1.12 | `TEXTO.tex:32` | nota: "desta mesma **série**" → "desta mesma **coleção**" |
| 1.13 | `TEXTO.tex:842` | apagado o recado interno `%Jorge, por favor verifique se funcionou a nota que inseri aqui` |
| 1.14 | `2-creditos.tex:34` | ficha: `\textsc{ii.}` e `\textsc{iii.}` → `\textsc{ii}.` e `\textsc{iii}.`, como o `\textsc{i}.` ao lado |
| 1.15 | `PRETAS.tex:1` (**quarta capa**) | "o surgimento da maniva**,** a mandioca**,** e o dilúvio" → "da maniva, **ou** mandioca, e o dilúvio" |

### Por que a emenda 1.8 conserta a contradição

O parágrafo dizia: "…**o irmão mais velho de Horonamɨ** fugiu rapidamente num
tipo de jangada e, enquanto fugia, transformou-se em espírito. **Seus** dois
irmãos Yoahiwë e Omawë correram e seguiram pelo rio."

O irmão mais velho de Horonamɨ **é** Yoahiwë (l. 432). Com o possessivo, Yoahiwë
fugia e, na frase seguinte, perseguia a si mesmo. Trocando "Seus" por "Os", os
dois que fogem passam a ser Yoahiwë e Omawë — que é exatamente o que a abertura
do capítulo seguinte diz: "Yoahiwë e Omawë fugiram rio abaixo" (l. 990). O
possessivo não tinha antecedente válido; era ele o defeito, não a lista de nomes.

---

## 1c. A capa: o que muda e o que **não** muda

Você perguntou se o terra pede correção na capa. Fui atrás e a resposta é:
**a quarta capa não precisa da emenda que eu tinha sinalizado, e precisa de outra,
menor.**

### O que eu sinalizei e retiro

Eu havia dito que "Omawë --- **irmão de Horonamɨ** ---" ficava pendurado numa
linha contraditória do miolo. Conferido com calma, **a filiação está certa** e
tem três apoios independentes:

1. `TEXTO.tex:432` — "Yoahiwë ou Yoawë, **o irmão mais velho de Horonamɨ**";
2. `TEXTO.tex:526` e `:990` — Yoahiwë e Omawë são "os dois irmãos" e fogem juntos;
3. `mi_trans_passaros/TEXTO.tex:2381` e `:2500` — o mesmo par, "Omawë e Yoahiwë",
   no livro irmão.

Logo, Yoahiwë é irmão de Horonamɨ **e** de Omawë, e portanto Omawë é irmão de
Horonamɨ. **Não mexer nessa linha da capa.** O que estava quebrado era o
possessivo da l. 526, já consertado.

### O que muda na capa — uma coisa só

> "…apresenta histórias como o surgimento da maniva, **a** mandioca, e o dilúvio…"
> → "…o surgimento da maniva, **ou** mandioca, e o dilúvio…"

Com as duas vírgulas, "a mandioca" se lê como **terceiro item de uma lista** —
como se o livro contasse o surgimento da maniva, o da mandioca e o dilúvio. São
duas histórias, não três, e "mandioca" é a glosa de "maniva". O "ou" desfaz a
lista falsa e mantém a explicação.

**Já aplicado em `PRETAS.tex`** (a quarta capa do miolo). **Falta aplicar no
arquivo de arte da capa**, que não está neste repositório — é do Lucas Kröeff e
do Pedro Botton. Uma palavra: trocar `a` por `ou` antes de "mandioca".

Nada mais da quarta capa muda. Conferi também: a lista dos outros três títulos do
segmento yanomami está correta, "quatro cadernos" bate, e a descrição de Horonamɨ
("grande pajé que surgiu dele mesmo e junto com as florestas") é a mesma dos
livros irmãos.

### Um ponto de atenção, não emenda

A capa diz que o dilúvio "deu origem **aos brancos**, os *napë*". O próprio miolo
define *napë* de forma mais larga: "os estrangeiros, **em geral** os brancos, ou
quem adotou seus costumes" (nota da l. 35). Não emendei — "os brancos" é
simplificação legítima de quarta capa —, mas fica o registro caso queira alinhar.

---

## 2. Decisões ainda abertas

### 2a. Yoahiwë × Yoasiwë — o irmão de Omawë tem dois nomes

O livro chama o mesmo personagem de **Yoahiwë** (9×), **Yoasiwë** (14×),
**Yoawë** (4×), **Totewë** (2×) e **Hëɨmɨriwë** (3×). Dois desses o próprio texto
apresenta como sinônimos declarados — "Yoahiwë ou Yoawë" (l. 432) e "Totewë,
outro nome de Yoasiwë" (l. 652) —, mas **Yoahiwë e Yoasiwë nunca são ligados**, e
alternam dentro do mesmo capítulo:

- l. 990 "**Yoahiwë** e Omawë fugiram rio abaixo"
- l. 1052 "Omawë, **Yoasiwë** e o sobrinho fizeram uma cerca"
- l. 1055 "onde Omawë e **Yoahiwë** se localizavam"
- l. 1141 "Omawë e **Yoasiwë** se surpreenderam"

No yanomami, o irmão de Horonamɨ é "Yoahiwë/Yoawë" (l. 550-552) e o de Omawë é
"Yoasiwë" (l. 692) — o que sugere que sejam **dois personagens diferentes** e que
o português os embaralhou. Pergunta para a Anne Ballester.

### 2b. `TEXTO.tex:526` — contradição no mesmo parágrafo

"Como perdeu seu sobrinho, **o irmão mais velho de Horonamɨ** fugiu rapidamente
num tipo de jangada e, enquanto fugia, transformou-se em espírito. **Seus dois
irmãos Yoahiwë e Omawë** correram e seguiram pelo rio, zangados."

**RESOLVIDO em 05/08 — ver 1.8.** O defeito era o possessivo "Seus", não a lista
de nomes. Com "Os dois irmãos", o parágrafo passa a bater com a l. 990. E, ao
contrário do que eu tinha escrito aqui, **a quarta capa não precisa mudar por
causa disso** — ver a seção 1c.

### 2c. `TEXTO.tex:665-681` — uma filha ou duas?

"os dois pegaram e levaram **a filha mais velha** de Raharariwë" (l. 665) →
"para conseguir pegar **as duas mulheres**, foi ele quem fez **as duas
mulheres** se levantarem. Depois de os dois pegarem essas **duas mulheres**"
(l. 675-676) → "pegaram **as filhas** do monstro" (l. 681). Começa em uma e
termina em duas.

### 2d. `TEXTO.tex:667` × `:673` — os dois eram anambés ou não?

L. 667: "embora **os dois** fossem **anambés-azuis** muito bonitos". L. 673-675:
"O irmão mais velho de Omawë se chamava Hëɨmɨriwë, **Anambé-Azul** […]; o nome do
irmão mais novo era Omawë, **Saíra-Paraíso**". Um é anambé e o outro é saíra.

E a l. 766 traz uma terceira: "Ele tinha o nome daquela **saíra-verde** tão
bonita" — verde, não paraíso.

A sintaxe da l. 673-676 **já foi consertada** (ver 1.9 e 1.10). O que continua
aberto é só o conteúdo: **três pássaros para dois irmãos**. Depende da tradutora.

### 2e. Grafia yanomami — divergências internas

**Não mexi em nenhuma, e é deliberado.** O Luan autorizou "aplicar as correções
que encontrou", mas a lição registrada no `REIMPRESSAO-MI.md` é explícita: *"não
deduza grafia de língua indígena a partir de frequência no corpus **nem de
coerência interna**; pergunte ao organizador."* É exatamente o que eu faria aqui.

A linha que separa estas do `?hete` e do `ĩƗha` do noite, que ele mandou
corrigir: lá eram **caracteres inválidos** (um `?` literal, um til descolado) —
defeito de codificação, não escolha ortográfica. Aqui são nomes próprios grafados
de dois jeitos, e qualquer um dos dois pode ser o certo. Vão para a Anne
Ballester.

| onde | uma forma | a outra |
|---|---|---|
| `TEXTO.tex:1014` | "Manaka**rari**yoma" (1×) | "Manaka**yari**yoma" (l. 992 e, no yanomami, l. 1217, 1218, 1234, 1236) |
| `TEXTO.tex:699` | "Raha**ri**wë" e `:977` "Rahariwë" | "Raha**rari**wë" (dezenas de vezes) |
| `TEXTO.tex:117` | "Pitawa**pë**teri" | "Pitawa**rewë**teri" (l. 105) e "Pitawarewë" (título do capítulo, l. 98) |
| `TEXTO.tex:375` | "Toromɨ" | "Toromɨriwë" (l. 319, 320, 363, 374, 376, 378) |

### 2f. `TEXTO.tex:310` — "Assim que foi."

Contra "Assim foi." na l. 30. A mesma alternância existe no `mi_trans_noite`
(l. 1300 contra seis "Assim foi"). Cheguei a emendar o noite e **desfiz**: com
dois livros do mesmo tradutor trazendo a forma, "[É] assim que foi" passa a
parecer tique de tradução, não erro. Uniformizar os dois ou deixar os dois.

### 2g. Menores — resolvidos em 05/08

O recado ao Jorge (`TEXTO.tex:842`), o `\textit{napë.}` (l. 1160), a "série" da
nota (l. 32) e os pontos do versalete na ficha entraram em 1.11-1.14.

### 2h. Menor que continua aberto

- `PRETAS.tex:5` e `FEITO.tex:22`-tipo — o `--` de "Unifal--\\textsc{mg}",
  "\\textsc{pgta}--Hup", "\\textsc{cesta}--\\textsc{usp}" e "hupd'äh--português"
  aparece em vários livros da coleção; em sigla composta o esperado é hífen.
  Deixei porque é escolha que atravessa a coleção inteira, não deste livro.

---

## 3. O yvyrupa foi reaberto para os travessões (05/08)

A varredura de travessões pegou **três `--` no `mi_yvyrupa`**, que a revisão de
fechamento não tinha visto. O Luan mandou corrigir e **estão emendados**:

- `POSFACIO.tex:15` — "cada Guarani é um profeta **--** e um poeta" (dentro da
  epígrafe de Bartomeu Melià);
- `TEXTO.tex:136` e `:138` — o par que abre e fecha o aposto das três origens
  divinas: "as três origens divinas **--** *ayvu porã rapyta* […] o amor infinito
  **--,** gerou aqueles…".

Contra **11** ocorrências de `---` no mesmo livro. Imprimiam meia-risca onde
deveria haver risca. O yvyrupa recompila com as 96 pp intactas.

---

## 4. Falsos alarmes — não "corrija"

- **"em cima" em duas palavras** ao lado de "embaixo" em uma — está certo assim
  nos dois casos.
- **`\textit{tu, tu, tu…}`** na l. 841 tem nota explicando o jogo com o verbo
  *tu*, "cozinhar em água". Não é onomatopeia solta.
- **As montanhas Ũaũaiwë, Rapai e Wãima** (l. 1188-1192) — conferido: as três são
  nomeadas e as três reaparecem coerentes.
- **ISBN 978-65-89705-68-0** — dígito verificador confere; "3.\\,ed." bate com a
  folha de rosto.
- **"através de", apóstrofos retos × curvos** — mantidos, como no resto da
  coleção.
