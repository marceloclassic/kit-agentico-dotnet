# Kit Agêntico .NET

**O projeto do Workshop Dev .NET IA · 14 e 15 de dezembro · 20h · ao vivo**

No workshop você monta uma esteira simples de desenvolvimento com Claude Code neste projeto: modelo e contexto na noite 1, skills e a ordem spec, plano, execução e revisão na noite 2. A mesma feature é feita primeiro só pedindo e depois na ordem, e você compara as duas versões no seu repositório.

Este README é o setup. Faça antes de 14 de dezembro, para a aula começar com tudo funcionando. A missão acontece ao vivo.

> Kit criado por **Michel Banagouro**, CTO da Leanwork e criador da Comunidade ASP .NET PRO.
> Versão 1.6 · dezembro de 2026

**Comece pelo `TUTORIAL.html`**, que vem fora do ZIP, junto com o link de download do kit: abra no navegador. É o passo a passo completo, do setup à missão, com os comandos prontos para copiar. Ele fica fora desta pasta de propósito: o agente lê os arquivos do projeto, e o tutorial tem as respostas da missão.

---

## O que tem neste repositório

```
CLAUDE.md                 ← o contexto que o agente lê ao abrir o projeto
.claude/
  settings.json           ← o que o agente pode fazer sozinho, o que pergunta e o que é proibido
  commands/               ← /spec, /plano e /verificar: os comandos do método
  LEIA-ME.md              ← explicação de cada regra e de cada comando
docs/
  arquitetura.md          ← onde mora cada coisa, e por quê
  specs/                  ← specs das features (já tem uma de exemplo)
  planos/                 ← planos de implementação gerados pelo /plano
src/Loja.Api/             ← a API: catálogo, carrinho e pedidos
tests/Loja.Tests/         ← testes de domínio e de API (xUnit)
guia/                     ← checklists de apoio
src/Loja.Api/wwwroot/     ← painel de teste em http://localhost:5000, com console HTTP
requisicoes.http          ← requisições prontas para testar a API à mão
```

A API é pequena de propósito (cerca de 15 arquivos). O assunto do workshop não é o projeto, é o método.

---

## Setup antes do workshop (cerca de 50 minutos)

### 1. Ferramentas

1. **SDK do .NET 11**: [dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
2. **Git** e uma conta no GitHub.
3. **Editor** para ler o diff: VS Code, Rider ou Visual Studio.

### 2. O seu repositório

O agente trabalha no seu repositório pelo MCP do GitHub, então o projeto precisa estar num repositório seu no GitHub.

1. Baixe o kit na área de membros e descompacte.
2. No GitHub, crie um repositório vazio (pode ser privado), sem README.
3. Na pasta do kit:

```bash
git init -b main
git add .
git commit -m "Kit Agêntico .NET"
git remote add origin <url-do-seu-repositorio>
git push -u origin main
dotnet test
```

Todos os testes verdes. Guarde o número de testes: é a sua linha de base.

### 3. Claude Code

1. Instale pelo instalador oficial, na [documentação do Claude Code](https://code.claude.com/docs/en/setup). O comando de instalação muda de tempos em tempos: pegue sempre na fonte.
2. Na pasta do kit, rode `claude` e faça login com a sua conta Claude (plano Pro ou superior).
3. Peça: "Explique a arquitetura deste projeto em 5 linhas." Se ele responder citando as camadas, o agente está lendo o `CLAUDE.md`.

### 4. MCP do GitHub

O MCP do GitHub deixa o agente ler e criar issues, abrir pull requests e acompanhar o pipeline.

1. No GitHub, gere um token em **Settings › Developer settings › Personal access tokens › Fine-grained tokens**:
   - **Repository access:** só o repositório do kit.
   - **Permissions:** Contents (leitura e escrita), Issues (leitura e escrita), Pull requests (leitura e escrita) e Actions (leitura).
2. No terminal, fora do Claude Code, na pasta do kit:

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ --header "Authorization: Bearer SEU_TOKEN"
```

O token fica salvo na sua configuração local do Claude Code. Não cole o token em arquivo do repositório.

### 5. MCP do Context7

O Context7 entrega ao agente a documentação atual das bibliotecas, em vez do que ele lembra do treinamento.

```bash
claude mcp add --transport http context7 https://mcp.context7.com/mcp
```

Não precisa de chave para o workshop.

### 6. Confira

```bash
dotnet --version   # 11.x
git --version
claude --version
claude mcp list    # github e context7 conectados
```

Se algum comando falhar, responda o email do workshop com o erro. Eu te ajudo antes de 14 de dezembro.

---

## A missão

Acontece ao vivo, em 14 e 15 de dezembro. Não precisa adiantar nada além do setup.

---

## Material de apoio

- [Checklist de sinais de alerta no diff](guia/checklist-sinais-de-alerta.md)
- [Checklist de segurança do agente](guia/checklist-seguranca-agente.md)
- [Páginas de decisão: quando usar spec, quando limpar o contexto, quando usar subagente, quando não usar o agente](guia/paginas-de-decisao.md)
- [Como a pasta .claude funciona](.claude/LEIA-ME.md)

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| `dotnet test` falha | Confira se o SDK é o 11 (`dotnet --version`). O `global.json` exige .NET 11. |
| `claude mcp list` mostra o GitHub com falha | Confira se o token tem acesso ao repositório do kit e as permissões do passo 4. Remova com `claude mcp remove github` e adicione de novo. |
| `/spec` não aparece como comando | Abra o `claude` na raiz do repositório (onde está a pasta `.claude`). |
| O agente pede aprovação para tudo | É o comportamento esperado para o que não está em `allow`. Leia o pedido antes de aprovar. Veja `.claude/LEIA-ME.md`. |

## Próximo passo

Depois do workshop, o **Dev .NET IA**: a formação completa de 10 encontros ao vivo, apresentada no fim da noite 2. Lá entram o Claude Code a fundo (hooks, subagents e MCPs) e o SDD em projeto real.
