# Escritório Agile

Escritório da Agile Digital Farma para o analista de tráfego. O time de agentes (Subidor, Otimizador Meta,
Otimizador Google, Resumo do Dia, Pré-Reunião, Pós-Reunião, Organizador, Auditor) vem pronto do servidor da
Agile: você instala uma vez, entra com o seu login do Dash e começa a usar na IA que você já usa.

Este repositório é o modelo da sua pasta **Escritorio-Agile**: as instruções para a IA e o lugar onde ela anota o
que aprende com você (preferências, fichas dos clientes, diário). As anotações ficam, por enquanto, no seu
computador. Senha e token não ficam em lugar nenhum.

## Para o analista

No app do Claude, abra a aba **Code**, comece uma conversa nova em **Local** (não em Nuvem) e escolha a pasta
**Documentos**, só para instalar. Cole o link deste repositório e peça: "instala o Escritório Agile". Depois,
quando ela pedir, entre com o seu e-mail e senha do Dash. Esse login é o único passo seu.

No Claude Code do terminal, no Codex ou no Gemini CLI, é só abrir a IA e fazer o mesmo pedido.

Você não precisa usar o GitHub nem atualizar nada: os agentes chegam prontos pelo servidor. O que cada agente faz,
como pedir e os erros comuns estão no [guia](guia/LEIA-PRIMEIRO.md).

## Para a IA que vai instalar

Faça só o bloco da IA em que você está rodando. Nunca peça senha nem token.

**Antes de baixar, confira que você roda no computador do analista.** Se a sua pasta de usuário não é a de um
Windows ou de um Mac (por exemplo, você está num servidor ou numa sessão em Nuvem), pare e diga ao analista:
"Abra uma conversa nova na aba Code, em Local, escolha a pasta Documentos e cole o pedido de novo." Baixar na
Nuvem deixa a pasta fora do computador dele.

### Baixar a pasta (todas as IAs, sem precisar de git)

Pasta de destino: `Escritorio-Agile` na pasta do usuário (no Windows, `%USERPROFILE%\Escritorio-Agile`; no Mac,
`~/Escritorio-Agile`).

1. Se já existir uma `Escritorio-Agile` antiga, **não apague**: renomeie para `Escritorio-Agile-backup`. Ela guarda
   memória do analista, e a pasta nova traz o que vale dela na primeira conversa.
2. Baixe o zip deste repositório e extraia no destino:
   - Windows (PowerShell):
     ```
     $z = "$env:TEMP\escritorio-agile.zip"
     Invoke-WebRequest "https://github.com/Agile-Digital/escritorio-agile-instalar/archive/refs/heads/main.zip" -OutFile $z
     Expand-Archive $z "$env:TEMP\escritorio-agile" -Force
     Move-Item "$env:TEMP\escritorio-agile\*-main" "$env:USERPROFILE\Escritorio-Agile"
     ```
   - Mac ou Linux: `curl -L https://github.com/Agile-Digital/escritorio-agile-instalar/archive/refs/heads/main.zip -o /tmp/ea.zip`, `unzip` e mover a
     pasta `*-main` para `~/Escritorio-Agile`.
   Com git instalado, `git clone` no mesmo destino também serve.

### App do Claude (Windows ou Mac, aba Code) e claude.ai

Aqui o login sai pelo conector do claude.ai. **Não** registre o agile-dash pelo terminal: um cadastro local com o
mesmo endereço esconde o conector do claude.ai.

1. Se existir uma instalação antiga, limpe antes (erro de "não encontrado" é normal):
   ```
   claude mcp remove agile-dash -s user
   claude mcp remove agile-dash -s project
   claude mcp remove agile-dash -s local
   ```
   Depois, baixe a pasta como em "Baixar a pasta" acima.
2. Peça ao analista para abrir **Customize > Connectors** (ou Configurações > Conectores), clicar em
   **Adicionar conector personalizado**, dar o nome **Agile Dash** e colar o endereço:
   `https://pvgsedivnpinnitchtig.supabase.co/functions/v1/mcp`. Depois, **Conectar**, entrar com o e-mail e a
   senha do Dash e clicar em **Autorizar**. Se o conector **Agile Dash** já estiver na lista, é só **Conectar**.
3. Daqui em diante ele trabalha sempre assim: aba **Code**, conversa nova, ambiente **Local** e a pasta
   **Escritorio-Agile** selecionada. A IA lê o `CLAUDE.md` da pasta, chama `quem_sou` e, na primeira vez, faz as
   boas-vindas.

### Claude Code no terminal

1. Rode:
   ```
   claude mcp remove agile-dash -s user
   claude mcp add --transport http -s user agile-dash https://pvgsedivnpinnitchtig.supabase.co/functions/v1/mcp
   ```
2. Login: rode `claude mcp login agile-dash` (abre o navegador; sem navegador, `--no-browser` mostra o link).
   O analista entra com o e-mail e a senha do Dash e clica em **Autorizar**. Alternativa: dentro da sessão,
   `/mcp`, escolher **agile-dash** e **Authenticate**.
3. Abra o Claude Code dentro da pasta `Escritorio-Agile` (`cd` até ela e `claude`). Ele lê o `CLAUDE.md` e chama
   `quem_sou`.

Os agentes aparecem como comandos (`/agile-dash:subidor`, `/agile-dash:otimizador-meta`...) onde a IA mostra
comandos do conector; em qualquer lugar, a ferramenta `agente` traz o roteiro.

### Codex

1. Rode:
   ```
   codex mcp add agile-dash --url https://pvgsedivnpinnitchtig.supabase.co/functions/v1/mcp
   codex mcp login agile-dash
   ```
2. O navegador abre o login do Dash: o analista entra e clica em **Autorizar**.
3. Abra a IA dentro da pasta `Escritorio-Agile`: ela lê o `AGENTS.md` (Codex) ou o `GEMINI.md` (Gemini) e chama
   `quem_sou`.

### Gemini CLI

1. Acrescente em `~/.gemini/settings.json` (sem apagar o que já existe):
   ```json
   { "mcpServers": { "agile-dash": { "httpUrl": "https://pvgsedivnpinnitchtig.supabase.co/functions/v1/mcp" } } }
   ```
2. Peça ao analista para digitar `/mcp auth agile-dash`, entrar com o login do Dash e clicar em **Autorizar**.
3. Abra a IA dentro da pasta `Escritorio-Agile`: ela lê o `AGENTS.md` (Codex) ou o `GEMINI.md` (Gemini) e chama
   `quem_sou`.

## O que o analista precisa saber

- Você só vê e só mexe nos seus clientes do Dash.
- Para subir campanha, o link que o Subidor pede é o da pasta de artes do cliente no Google Drive.
- Toda ação na conta mostra o resumo antes e só sai com o seu sim, com o motivo. Campanha nova nasce pausada.
- As ações e as ideias de otimização que surgirem vão para a Agile, para melhorar o time.
- A tela de login do Dash só autoriza a sua IA (no seu computador) ou o claude.ai. Se aparecer "Bloqueado",
  recuse e avise a Agile.
- Acesso desligado: quem liga é a Agile, no Dash.
