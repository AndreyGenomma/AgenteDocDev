# Guia de Instalação — Agente para Claude Code

Bem-vindo! Este guia explica como instalar um agente no Claude Code com VS Code.

> **Sobre os exemplos deste guia:**
> Os caminhos usam `AgenteDocDev` como nome de exemplo — este é o nome do agente que você está instalando agora. Se no futuro você instalar outros agentes, cada um terá seu próprio nome e suas próprias pastas separadas, seguindo exatamente esta mesma estrutura.

---

## O que você vai ter ao final

```
~\.claude\
├── commands\
│   └── AgenteDocDev.md       ← arquivo do agente (não edite)
└── contexto\
    └── AgenteDocDev\         ← cada agente tem sua própria pasta aqui
        └── CONTEXTO.md       ← VOCÊ EDITA ESTE ARQUIVO

~\OneDrive - genommalabinternacional\AgentsClaudeCode\
└── AgenteDocDev\             ← pasta de trabalho deste agente
    ├── arquivos_analise\     ← coloque seus arquivos aqui
    └── relatorios\           ← relatórios gerados pelo agente
```

> 💡 Quando instalar um segundo agente, por exemplo `AgenteFinanceiro`, a estrutura será idêntica — só o nome da pasta muda. Você nunca mistura arquivos de agentes diferentes.

---

## Passo 1 — Instalar o Node.js (necessário para o Claude Code)

O Claude Code é instalado via NPM, que vem junto com o Node.js.

1. Acesse: **https://nodejs.org**
2. Baixe a versão **LTS** (recomendada)
3. Execute o instalador e siga os passos (pode deixar tudo padrão)

Após instalar, abra o terminal do VS Code com `Ctrl + backtick` e verifique:

```powershell
node --version
npm --version
```

Se aparecerem números de versão nos dois comandos, está ok.

---

## Passo 2 — Instalar o Claude Code

```powershell
npm install -g @anthropic-ai/claude-code
```

Verifique se instalou:

```powershell
claude --version
```

---

## Passo 3 — Fazer login no Claude

```powershell
claude
```

Na primeira vez, ele vai pedir para você autenticar com sua conta Anthropic. Siga as instruções na tela.

---

## Passo 4 — Criar as pastas necessárias

> 💡 Para saber o caminho exato da sua pasta de usuário, abra o terminal e digite `echo $HOME`.

Abra o **Explorador de Arquivos** e siga as etapas abaixo.

### 4.1 — Registrar o agente no Claude Code

Navegue até `C:\Users\SEU_USUARIO\.claude\`.

- Se a pasta `.claude` não existir, crie-a
- Dentro de `.claude`, verifique se já existe a pasta `commands`
  - Se não existir, crie-a

> ⚠️ A pasta `commands` é compartilhada por todos os agentes — você não precisa criar uma nova a cada instalação, só verificar se já existe.

Resultado: `C:\Users\SEU_USUARIO\.claude\commands\`

### 4.2 — Criar a pasta de contexto deste agente

Dentro de `.claude`, verifique se já existe a pasta `contexto`.
- Se não existir, crie-a
- Dentro de `contexto`, crie a pasta com o nome do agente: `AgenteDocDev`

> 💡 Cada agente que você instalar terá sua própria pasta dentro de `contexto\`. Exemplo: `contexto\AgenteDocDev\`, `contexto\AgenteFinanceiro\`, etc.

Resultado: `C:\Users\SEU_USUARIO\.claude\contexto\AgenteDocDev\`

### 4.3 — Criar a pasta de trabalho deste agente

Navegue até:
```
C:\Users\SEU_USUARIO\OneDrive - genommalabinternacional\
```

- Verifique se já existe a pasta `AgentsClaudeCode`
  - Se não existir, crie-a
- Dentro de `AgentsClaudeCode`, crie a pasta `AgenteDocDev`
- Dentro de `AgenteDocDev`, crie duas pastas:
  - `arquivos_analise`
  - `relatorios`

> 💡 `AgentsClaudeCode` é a pasta-mãe de todos os seus agentes. Cada agente instalado terá sua própria subpasta aqui com seus arquivos e relatórios separados.

Resultado:
```
AgentsClaudeCode\
└── AgenteDocDev\
    ├── arquivos_analise\
    └── relatorios\
```

---

## Passo 5 — Copiar os arquivos do agente

Abra a pasta onde você baixou os arquivos deste agente. Você vai encontrar:
- `AgenteDocDev.md` — o arquivo do agente
- `CONTEXTO.md` — as instruções de comportamento

### 5.1 — Copiar o arquivo do agente

Copie `AgenteDocDev.md` para:
```
C:\Users\SEU_USUARIO\.claude\commands\
```

### 5.2 — Copiar o contexto

Copie `CONTEXTO.md` para:
```
C:\Users\SEU_USUARIO\.claude\contexto\AgenteDocDev\
```

> ⚠️ Atenção: copie para a pasta `AgenteDocDev` dentro de `contexto`, não direto em `contexto\`. Cada agente tem seu próprio `CONTEXTO.md` separado.

---

## Passo 6 — Abrir o VS Code na pasta de trabalho

Abra o VS Code e use **Arquivo → Abrir Pasta**, navegando até:
```
C:\Users\SEU_USUARIO\OneDrive - genommalabinternacional\AgentsClaudeCode\AgenteDocDev
```

Ou pelo terminal:
```powershell
code "$HOME\OneDrive - genommalabinternacional\AgentsClaudeCode\AgenteDocDev"
```

---

## Passo 7 — Usar o agente

Coloque seus arquivos dentro de `arquivos_analise`.

Abra o Claude Code com `Ctrl + Esc` e digite:

```
/AgenteDocDev
```

---

## Como mudar o comportamento do agente

Abra e edite o arquivo de contexto deste agente:
```
C:\Users\SEU_USUARIO\.claude\contexto\AgenteDocDev\CONTEXTO.md
```

Você pode mudar:
- O tipo de análise
- Se o agente deve buscar dados na internet
- O formato do relatório gerado
- Alertas e limites customizados
- Qualquer instrução especial

Na próxima vez que rodar `/AgenteDocDev`, o agente já usa o contexto atualizado.

---

## Dúvidas comuns

**Não consigo ver a pasta `.claude` no Explorador de Arquivos:**
→ Ela pode estar oculta. No Explorador, clique em **Exibir → Mostrar → Itens ocultos**.

**Erro ao rodar `npm install` — "npm não é reconhecido":**
→ O Node.js não foi instalado corretamente. Baixe em https://nodejs.org, reinstale e feche/reabra o terminal.

**O comando /AgenteDocDev não aparece no Claude Code:**
→ Feche e reabra o Claude Code no VS Code. Às vezes precisa recarregar.

**Quero instalar um segundo agente:**
→ Siga o mesmo guia do início. As pastas `commands` e `AgentsClaudeCode` já existem — você só precisa criar a nova subpasta com o nome do novo agente em `contexto\` e em `AgentsClaudeCode\`.

**Quero que o relatório saia em outro formato:**
→ Edite o `CONTEXTO.md` dentro da pasta `contexto\AgenteDocDev\` e ajuste a seção "Formato de Saída".
