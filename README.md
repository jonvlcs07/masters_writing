# texkit — LaTeX no terminal + Neovim + Overleaf

Você escreve no Neovim, compila localmente com um comando, e o projeto fica
sincronizado com o Overleaf, onde seus orientadores leem, comentam e editam.

```
 Neovim (ntex) ──► tex build / <espaço>ll ──► build/main.pdf  (zathura/Skim, SyncTeX)
      │
      └─ tex sync / <espaço>os ──► git ◄──► git.overleaf.com ◄──► orientadores no navegador
```

## Instalação

```bash
tar xzf latex-nvim-kit.tar.gz && cd latex-nvim-kit
./install.sh                 # TeX Live completo (mesmo do Overleaf, ~5 GB)
./install.sh --tex=basic     # versão menor
./install.sh --tex=skip      # se você já tem TeX Live
./install.sh --ltex          # + correção gramatical em PT-BR (opcional)
```

Funciona em Ubuntu/Debian, Arch, Fedora e macOS (Homebrew). **O Neovim (≥ 0.11) já precisa estar instalado** — o script não instala nem
atualiza o Neovim. Ele instala o TeX Live, o latexmk, o leitor de PDF (zathura no
Linux, Skim no Mac), o fzf/ripgrep e o texlab.

O que é instalado:

| Onde | O quê |
|---|---|
| `~/.local/bin/tex` | o comando que faz tudo (build, sync, clone…) |
| `~/.local/bin/ntex` | abre o Neovim com a config de LaTeX |
| `~/.config/nvim-tex/` | config separada: **seu `~/.config/nvim` não é tocado** |
| `~/.local/share/texkit/templates/` | templates de artigo e dissertação (abnTeX2) |

Se existir um `~/.config/nvim/init.vim`, o `ntex` o carrega (sem alterá-lo), com os plugins do
vim-plug em `~/.local/share/nvim/plugged`, e soma a parte de LaTeX. Em conflito vale a config
pessoal: tema, nvim-cmp (no lugar do blink.cmp) e atalhos como `<espaço>ff`, `fb` e `fs`.
Copilot e Augment ficam desligados no `ntex`, mesmo que a config pessoal os ative.
Para abrir só com a config do kit: `TEXKIT_PURO=1 ntex main.tex`.

### Distribuições antigas (ex.: Ubuntu 20.04)

- O TeX Live do apt é antigo. Alternativa sem sudo: instalador oficial do TUG em
  `~/texlive/<ano>` e depois `./install.sh --tex=skip`. O `tex` e o `ntex` acham essa
  pasta sozinhos. Se quiser `latexmk` etc. direto no shell, ponha o diretório no **fim**
  do PATH (ele também tem um binário `tex`, que encobriria o do texkit):
  `export PATH="$PATH:$HOME/texlive/2026/bin/x86_64-linux"`
- O fzf-lua exige fzf ≥ 0.36. Com o fzf em `~/.fzf`: `cd ~/.fzf && git pull && ./install --bin`.
- O VimTeX está fixo na v2.18 porque as versões seguintes exigem Neovim ≥ 0.12.4.

## Pré-requisito do Overleaf: Git

A integração Git do Overleaf é **recurso premium**. Muitas universidades
brasileiras têm licença institucional (Overleaf Commons) — entre no Overleaf
com o e-mail institucional e veja se aparece *Menu → Git*. Também vale se o
**dono do projeto** for premium: aí todos os membros podem usar git nele.

1. Overleaf → *Account Settings* → *Git Integration* → **Generate token**.
2. No primeiro `tex clone`/`tex sync`, o git pede usuário e senha:
   usuário `git`, senha = o token. Ele fica guardado (Keychain no macOS,
   `~/.git-credentials` no Linux).

Sem plano premium: `tex zip` gera um zip para *New Project → Upload Project*
(é envio manual, sem sincronização).

## Uso diário

```bash
# Projeto que já existe no Overleaf
tex clone https://www.overleaf.com/project/64f0c0ffee...   # copie a URL do navegador
cd 64f0c0ffee... && ntex main.tex

# Projeto novo, criado aqui
tex new eqm --dissertacao          # ou --artigo
cd eqm
# crie um projeto EM BRANCO no Overleaf, copie o ID da URL:
tex link <ID> && git fetch overleaf
git reset --soft overleaf/main     # ou overleaf/master; só na 1ª vez e só com projeto em branco
tex sync "versão inicial"
tex web                            # abre no navegador → Share → convide os orientadores
```

| Comando | O que faz |
|---|---|
| `ntex main.tex` | abre o editor |
| `tex sync ["msg"]` | commit das suas mudanças, puxa as dos orientadores, envia ao Overleaf e, se houver um remote `origin`, ao GitHub |
| `tex status` | o que falta sincronizar com o Overleaf |
| `tex build` | compila uma vez; mostra só os erros com arquivo:linha |
| `tex watch` | recompila a cada salvamento |
| `tex view` | abre o PDF |
| `tex web` | abre o projeto no Overleaf |
| `tex clean` | apaga o PDF e os auxiliares |
| `tex new <pasta> --artigo` | cria um projeto (ou `--dissertacao`) |
| `tex clone <URL>` | baixa um projeto do Overleaf |
| `tex link <ID>` | liga a pasta atual a um projeto do Overleaf |
| `tex zip` | zip para upload manual (plano gratuito) |
| `tex main cap.tex` / `tex engine lualatex` | arquivo principal / compilador |
| `tex doctor` / `tex help` | confere a instalação / lista os comandos |

**Rotina:** `tex sync` → `ntex main.tex` → `<espaço>ll` → escrever → `<espaço>os`.

**Dica de hábito:** rode `tex sync` (ou `<espaço>os`) ao **começar** e ao
**terminar** cada sessão de escrita. Conflitos só acontecem quando você e o
orientador mudam o mesmo parágrafo entre duas sincronizações.

### No Neovim (`ntex`)

**Compilar e sincronizar**

| Atalho | Ação |
|---|---|
| `<espaço>ll` | liga/desliga a compilação contínua |
| `<espaço>lv` | mostra no PDF o trecho onde o cursor está |
| Ctrl+clique no PDF | volta para a linha no Neovim (zathura) |
| `<espaço>le` | abre/fecha a lista de erros |
| `<espaço>lk` / `<espaço>lc` | para a compilação / limpa os auxiliares |
| `<espaço>ob` | compila uma vez (`tex build`) |
| `<espaço>os` | **sincroniza** (`tex sync`; pede mensagem, Enter = automática) |
| `<espaço>ot` / `<espaço>ow` | status / abre no Overleaf |

**Outline**

| Atalho | Ação |
|---|---|
| `<espaço>lt` | **abre/fecha o outline**, do texto ou de dentro dele |
| `Enter` | vai para a seção e fecha |
| `o` | vai para a seção e mantém aberto |
| `L` | mostra/esconde os labels |
| `-` / `+` | menos / mais níveis |
| `f` / `F` | filtra / limpa o filtro |
| `r` / `h` | atualiza / mostra ou esconde a ajuda |
| `q` ou `Esc` | fecha |
| `Ctrl+H` / `Ctrl+L` | vai para o outline / volta ao texto (atalhos da config pessoal) |

**Navegar**

| Atalho | Ação |
|---|---|
| `]]` / `[[` | próxima seção / anterior |
| `]m` / `[m` | próximo `\begin` / anterior |
| `%` | alterna entre `\begin` e `\end` |
| `<espaço>ff` / `<espaço>fg` | busca arquivo / busca texto no projeto |

**Editar**

| Atalho | Ação |
|---|---|
| `Ctrl+S` (inserção) | lista labels em `\ref{}` e citações em `\cite{}`; Enter aceita (nvim-cmp da config pessoal) |
| `cse` / `dse` | troca / remove o ambiente em volta |
| `csc` / `dsc` | troca / remove o comando em volta |
| `tss` | põe/tira o `*` do ambiente (`table` ↔ `table*`) |
| `ts$` | alterna equação no texto / em destaque |
| `F7` / `F6` (com seleção) | envolve num comando / num ambiente |
| `dae` / `ci$` | apaga o ambiente inteiro / reescreve a equação |

**Ortografia (pt_br + en)**

| Atalho | Ação |
|---|---|
| `]s` / `[s` | próximo erro / anterior |
| `z=` | sugestões |
| `zg` | adiciona a palavra ao dicionário |

Aperte `<espaço>` e espere: o which-key mostra todos os atalhos.
Na primeira vez que abrir um `.tex`, o Neovim pergunta se pode baixar o
dicionário `pt_br` — responda sim.

## Como funciona (e por que não bagunça o projeto dos orientadores)

- Os PDFs e auxiliares vão para `build/`. Isso e o arquivo local `.texkit`
  são ignorados via `.git/info/exclude`, então **nada disso sobe** para o
  Overleaf — nem mesmo um `.gitignore`.
- O compilador local precisa ser o mesmo do Overleaf (*Menu → Compiler*).
  O padrão é pdfLaTeX; se mudar lá, rode `tex engine lualatex` aqui.
- O Overleaf só tem um branch (`main` ou `master`; o `tex` descobre qual) e histórico linear; o `tex sync`
  usa `pull --rebase` para respeitar isso.
- Comentários e "track changes" do Overleaf ficam só no Overleaf (não
  passam pelo git). Para ler os comentários do orientador: `tex web`.

### Conflito

Se o `tex sync` avisar de conflito:

```bash
git status                  # mostra os arquivos em conflito
ntex capitulos/02-...tex    # procure <<<<<<< e escolha o texto certo
git add capitulos/02-...tex && git rebase --continue && tex sync
# ou, para desistir e voltar ao estado anterior:  git rebase --abort
```

## macOS: Skim

No Skim → *Preferências → Sincronizar*: marque "Verificar alterações" e, em
"PDF-TeX Sync", escolha *Custom*, comando `ntex`, argumentos
`--headless -c "VimtexInverseSearch %line '%file'"`.
Cmd+Shift+clique no PDF volta para o Neovim.
