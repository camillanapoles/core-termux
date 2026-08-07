# Plano: Port `core-termux` → `core-linux` (Pop!_OS x86_64)

## Decisões técnicas (justificadas)

| # | Decisão | Por quê |
|---|---|---|
| 1 | **Fork Linux-puro** (não multi-OS) | 80% da complexidade do repo é work-around Android (glibc-repo, proot, helper.c, bun-shim com asm aarch64, turbopack ELF-patcher). No Pop!_OS isso é **código morto**. Deletar = repo ~40% menor, sem armadilhas. Você disse "exatamente mesmo projeto na máquina" — não "manter Termux compat". |
| 2 | **Target `~/.local/bin`** (sem sudo) | Projeto já é XDG (`~/.local/share`, `~/.cache`, `~/.config`). Pop!_OS tem `~/.local/bin` no PATH default. Mantém filosofia no-sudo original. |
| 3 | **Paridade 31 AI tools** | Você pediu "mesmo projeto". Portar todos; substituir arm64-only (freebuff/oh-my-pi/codegraph) por x86_64 equivalente ou drop documentado. |
| 4 | **systemd p/ DBs + xdg-open/xclip + GPU detection** | Você pediu pra "refletir melhorias". São os 3 jeitos certos de fazer no Linux. Sem inventar features. |
| 5 | **Preservar esqueleto e UX** | `import` system, `cli/core.sh` dispatcher, `utils/log.sh` TUI, banners, tips — tudo isso é o charme do projeto e porta limpo. Usabilidade impecável = mesmo `core install ai` UX. |

## Mapeamento de incompatibilidades (resumo executivo)

| Bloqueio | Sites | Correção |
|---|---|---|
| Shebang `#!/data/data/com.termux/.../bash` | 123 arquivos | sed → `#!/usr/bin/env bash` |
| `pkg install` | ~70 sites | Novo `_pkg_install` dispatch → `apt-get` (Pop!_OS) |
| `$PREFIX/bin` install target | ~50 sites | `CORE_BIN_DIR=~/.local/bin` |
| `/data/data/com.termux/...` paths | ~25 sites (C helpers, installers) | Deletar C helpers; usar `~/.local/share/core-termux-data` |
| `glibc-repo`/`glibc`/`ld-linux-aarch64.so.1` | 13 AI tools | **Deletar** — glibc nativo no Linux |
| `proot`/`proot-distro` Ubuntu | 13 AI tools + bun | **Deletar** — Linux já é Linux |
| arm64 hardcoded downloads | ~15 sites | `_arch()` dispatch → `uname -m` (x86_64/amd64) |
| `*_helper.c` (11 arquivos C) | 11 arquivos | **Deletar** — binário roda direto |
| `bun-android-shim.c` + `bun-bundle.c` | 1 tool | **Deletar** — bun x86_64 oficial |
| `turbopack` ELF-patcher (node-glibc) | 1 tool | **Deletar** — Node x86_64 + `corepack enable` |
| `termux-open-url`/`termux-dialog`/`termux-clipboard-set` | `core open`, `core voice` | `xdg-open`, `arecord`+whisper (ou drop), `xclip`/`wl-copy` |
| Termux-specific package names | `nodejs-lts`, `ncurses-utils`, `lsd`, `glibc` | Tabela de mapeamento → `nodejs`, `ncurses-bin`, etc. |
| `ui` module (font.ttf, colors.properties, extra-keys) | 1 module (4 tools) | **Stub** — sem significado fora Termux; avisar "N/A no Linux" |
| Postgres `$PREFIX/var/lib/postgresql` | `pg.sh` | `pg_lsclusters`/`systemctl`/`pg_ctlcluster` |

---

## Plano de execução (6 fases)

### Fase 0 — Setup (não-toca código original ainda)
- **0.1** Criar branch `feature/linux-port` a partir de `feature/initial-code-analys`
- **0.2** Commit inicial: snapshot do estado atual (preserva AGENTS.md/.claude/.gitnexus)
- **0.3** Salvar backup dos arquivos críticos para referência (`install.sh`, `claude-code/install.sh`, `bun/install.sh`) em `_reference/` (gitignored) — para consulta durante o port

### Fase 1 — Infraestrutura base (esqueleto portável)
- **1.1** Sed massivo: `#!/data/data/com.termux/files/usr/bin/bash` → `#!/usr/bin/env bash` em todos os 133 `.sh` + `install.sh`
- **1.2** Reescrever `core/utils/env.sh`:
  - Adicionar `CORE_OS="linux"`, `CORE_ARCH=$(uname -m)` (x86_64)
  - `CORE_PREFIX="${CORE_PREFIX:-$HOME/.local}"` (nova variável central)
  - `CORE_BIN_DIR="$CORE_PREFIX/bin"`
  - Manter `CORE_CONFIG/CACHE/DATA` XDG (já está certo)
- **1.3** Criar `core/utils/pkg.sh` — **dispatcher de pacotes**:
  ```bash
  _pkg_install() {              # substitui "yes | pkg install X"
    command -v "$2" &>/dev/null && return 0
    sudo apt-get install -y "$1" || apt-get install -y "$1"
  }
  _pkg_is_installed() { dpkg -s "$1" &>/dev/null; }
  ```
  Source em `utils/bootstrap.sh` para ficar disponível globalmente.
- **1.4** Criar `core/utils/arch.sh`:
  ```bash
  _arch_suffix() {  # retorna "x64" | "arm64" baseado em uname -m
    case "$(uname -m)" in x86_64|amd64) echo "x64";; aarch64|arm64) echo "arm64";; esac
  }
  ```
- **1.5** Atualizar `core/bin/core`: URL de update-check → novo repo (`camillanapoles/core-linux` ou mantém mas aponta pra branch linux)

### Fase 2 — Bootstrap installer
- **2.1** Reescrever `install.sh`:
  - Remover `pkg install ncurses-utils/git/glow/gh/ripgrep/jq/bat` → usar `_pkg_install` com nomes Debian (`ncurses-bin`, `git`, `glow`[cargo/apt], `gh`[apt], `ripgrep`, `jq`, `bat`)
  - Nota: `glow` não está no apt default Pop!_OS → instalar via `gh` repo ou instrução manual
  - `create_symlink`: `$PREFIX/bin/core` → `$HOME/.local/bin/core` (mkdir -p antes)
  - Manter toda a UX (banner, progress_bar, log_step) — intacta
- **2.2** Detecção de OS no início: se não Linux x86_64, abortar com mensagem clara

### Fase 3 — Modules (9 módulos)

**3.1 `lang` (8 tools)** — substituir `pkg` por `_pkg_install` + drops:
- `nodejs`: instalar via NodeSource (curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -)
- `python`: `apt-get install python3 python3-pip python3-venv`
- `golang`: `apt-get install golang-go` (ou download oficial tarball p/ versão recente)
- `rust`: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- `clang`: `apt-get install clang build-essential`
- `php`/`perl`: `apt-get install php-cli perl`
- `bun`: **REESCREVER totalmente** (~700 → ~80 linhas):
  - Deletar `src/*.c` (bun-android-shim, bun-bundle)
  - Deletar `_install_bun_android`, `_install_bun_proot`, `_bun_detect_ubuntu_root`
  - Manter `_ensure_bun`/`_install_pkg_fallback`/`_uninstall_pkg_fallback` (são genéricos, lógica bun→npm)
  - Install: `curl -fsSL https://bun.sh/install | bash` (oficial, detecta x86_64 sozinho)
  - PATH: `~/.bun/bin` (não hardcoded Termux)
- `turbopack`: **REESCREVER** — deletar `bin/node-glibc.sh`, `bin/patch-interp.py`, `bin/precheck-native.js`. Vira `corepack enable && corepack prepare turbo@latest --activate` (5 linhas)

**3.2 `db` (5 tools)** — systemd migration:
- `postgresql`: `apt-get install postgresql` + usar `systemctl`/`pg_lsclusters`/`pg_ctlcluster`
- `redis`: `apt-get install redis-server` + `systemctl`
- `mariadb`: `apt-get install mariadb-server`
- `sqlite`: `apt-get install sqlite3 libsqlite3-dev`
- `mongodb`: `apt-get install mongodb-org` (via repo oficial MongoDB)
- Reescrever `core/cli/commands/pg.sh`:
  - Deletar paths `$PREFIX/var/lib/postgresql`
  - Usar `pg_lsclusters` para listar, `pg_ctlcluster <ver> main start/stop` para gerenciar
  - Manter UX do menu (`core pg` interativo)

**3.3 `ai` (31 tools)** — coração do port, 5 estratégias:

*Estratégia A — Native binary download (12 tools: claude-code, opencode, cline, cursor-cli, ampcode, qoder, kilocode-cli, kimchi, mimocode, oh-my-pi, antigravity-cli, freebuff):*
Cada installer colapsa de ~325 linhas para ~60:
- Deletar: `_claude_detect_ubuntu_root`, `_install_claude_native`, `_install_claude_proot_glibc`, `_install_claude_proot`, `_compile_claude_helper`, `_claude_install_deps_native`, `helper/*.c`, `bin/*.proot`
- Novo install: 
  ```bash
  arch=$(_arch_suffix)  # "x64"
  tarball="${TOOL}-linux-${arch}.tar.gz"
  curl -fsSL "$URL" -o /tmp/$tarball
  tar -xzf /tmp/$tarball -C "$TOOL_DATA_DIR"
  ln -sf "$TOOL_DATA_DIR/$TOOL" "$CORE_BIN_DIR/$TOOL"
  ```
- Deletar `read_select "Installation method"` (não há mais escolha — só 1 path)
- Verificar upstream tem x86_64 release (alguns como freebuff podem ser só arm64 → fallback npm ou drop)
- Manter `_get_latest_*_version`, `update_*`, `uninstall_*`, `reinstall_*` (lógica version check é portátil)

*Estratégia B — Bun/npm (11 tools: qwen-code, gemini-cli, openclaude, openclaw, pi, minimax-cli, kimi-code, ctx7, openspec, supercode, command-code):*
- Quase zero mudança: `_ensure_bun` + `_install_pkg_fallback` já portados na Fase 3.1
- Trocar `pkg install nodejs-lts` por `_pkg_install nodejs node` 
- `command-code/install.sh`: `$PREFIX/bin/command-code` → `$CORE_BIN_DIR/command-code`

*Estratégia C — Ollama:* `apt-get install ollama` (ou curl oficial) — usa GPU auto (RTX 4070)

*Estratégia D — Go build (engram, gentle-ai, gga):*
- Trocar `$PREFIX/bin` → `$CORE_BIN_DIR`
- `pkg install golang` → `_pkg_install golang-go go`
- Deletar `gentle-ai/termux-patches.go` e `gga/termux.patch` (não há mais o que patchear)

*Estratégia E — Python (hermes-agent, mistral-vibe):*
- hermes: deletar extras `.[termux-all]`/`.[termux]` e `constraints-termux.txt`; usar `pip install hermes-agent`
- mistral: deletar `ANDROID_API_LEVEL=24`; `pip install mistral-vibe` direto

*Estratégia F — Outros:*
- codex: `@mmmbuto/codex-cli-termux` → versão não-termux se existir, senão manter
- codegraph: arm64 tarball → verificar x86_64 release; fallback `npx gitnexus`

**3.4 `editor`** — `apt-get install neovim` + NvChad installer (já é curl|bash, portável)

**3.5 `dev` (20+ tools)** — trocar `pkg` por `_pkg_install` em cada `install.sh`. Casos notáveis:
- `gh`: `apt-get install gh` via repo oficial GitHub
- `cloudflared`: `curl -L https://github.com/cloudflare/cloudflared/releases/latest/.../cloudflared-linux-amd64`
- `udocker`: pip install
- `proot`: **DROP** (sem sentido no Linux nativo) ou substituir por aviso
- `tmux`, `make`, `fzf`, `jq`, `bat`, `tree`, `wget`, `curl`, `bc`, `lsd`: apt-get direto

**3.6 `npm` (12 tools)** — trocar `pkg install nodejs-lts` por `_pkg_install nodejs node` em cada um. `npm install -g <pkg>` continua idêntico.

**3.7 `shell`** — quase 100% portátil:
- `pkg install zsh lsd bat fzf zoxide` → `_pkg_install zsh/lsd/bat/fzf/zoxide`
- Oh My Zsh install: `curl ... | sh` (já portátil)
- Plugins (powerlevel10k, autosuggestions, etc): clone git — portátil
- Persistent Directory hook: zsh — portátil
- Manter tudo

**3.8 `ui`** — **stub**:
- Criar `core/modules/ui.sh` que avisa: "UI module is Termux-specific and not applicable on Linux. Skipping."
- Ou: repurposing leve (instalar fontes em `~/.local/share/fonts`, configurar tema terminal) — **decidir depois** (stub por ora)

**3.9 `auto`** — `n8n`: `npm install -g n8n` (já portátil). Drop `pkg install nodejs-lts`.

### Fase 4 — Commands (13 commands)
- **`open.sh`**: `termux-open-url` → `xdg-open` (com fallback `wslview`/`python -m webbrowser`)
- **`voice.sh`**: **DROP** ou reescrever com `arecord` + OpenAI Whisper API (você decide — drop por ora, feature flag p/ depois)
- **`pg.sh`**: reescrito conforme Fase 3.2
- **`init.sh`**: já portátil (usa `package.json` detection). Só shebang.
- **`env.sh`**, **`brain.sh`**, **`--version.sh`**, **`install.sh`**, **`list.sh`**, **`show.sh`**, **`update.sh`**, **`uninstall.sh`**, **`reinstall.sh`**: shebang only (lógica portátil)

### Fase 5 — Melhorias Linux-native (as 3 que valem)
- **5.1 `core/utils/gpu.sh`**: detecta NVIDIA via `nvidia-smi`, exporta `CORE_HAS_NVIDIA_GPU=1`, `CORE_GPU_NAME`. Ollama installer usa pra confirmar GPU.
- **5.2 `core/utils/systemd.sh`**: wrapper `_service_enable/start/stop/status <svc>` para DBs
- **5.3 Clipboard**: `core/utils/clipboard.sh` com `_clipboard_copy`/`_clipboard_paste` (wl-copy/xclip/selinux)

### Fase 6 — README + testes + commit
- **6.1** Reescrever `README.md`:
  - Trocar badge nome → `core-linux`
  - Remover "exclusively for Termux on Android"
  - Adicionar seção "Requirements: Pop!_OS 24.04 / Ubuntu 24.04 / Debian 13 x86_64"
  - Atualizar install one-liner: `curl -fsSL https://raw.githubusercontent.com/camillanapoles/core-linux/main/install.sh | bash`
  - Documentar diferenças do Termux original (proot/helper.c removidos, etc)
- **6.2** Teste end-to-end:
  - `bash install.sh` funciona
  - `core` mostra help
  - `core install lang --bun` funciona (binário em `~/.local/bin/bun`)
  - `core install ai --claude-code` funciona (claude em `~/.local/bin/claude`)
  - `core install db --postgresql` + `core pg` menu funciona via systemctl
  - `core brain` funciona
  - `core open` abre xdg-open
- **6.3** Commits granulares por fase (1 commit por módulo), mensagem `feat(linux): port <module> from Termux to Pop!_OS x86_64`

---

## O que NÃO vou fazer (escopo explícito)
- ❌ Manter compatibilidade dupla Termux+Linux (vira código morto no Termux)
- ❌ Migrar para Python/Go/Rust (mantém bash — é o charme do projeto e você disse "gosto muito de como é feito")
- ❌ Adicionar features que não existiam (só as 3 melhorias Linux-native mínimas)
- ❌ Mexer no `ui` module profundamente (stub por ora)
- ❌ Reescrever `core voice` (drop, feature flag pra depois)

## Riscos & mitigações
| Risco | Mitigação |
|---|---|
| Alguns AI tools não têm release x86_64 (freebuff, oh-my-pi, codegraph) | Verificar cada um; drop com aviso claro ou fallback npm/Go-build |
| `glow` não está no apt default Pop!_OS | Instalar via `gh` releases ou instrução de instalação manual |
| Perda de histórico git do upstream | Branch nova preserva tudo; fork mantém remote `upstream` p/ sync futuro |
| Sistema pode não ter `sudo` configured | `_pkg_install` tenta sudo, fallback apt-get direto, fallback instrução manual |

## Ordem de execução recomendada
Fase 0 → 1 → 2 (testar `install.sh` + `core` help) → 3.1 bun (testar) → 3.3 Estratégia B (11 npm tools, rápido) → 3.3 Estratégia A (12 binary tools, iterativo) → 3.2 db → 3.5-3.9 → 4 → 5 → 6

**Estimativa: ~50-70 arquivos modificados, ~30 deletados (helper.c/shim/turbopack), 4-6 horas de execução granular com testes.**