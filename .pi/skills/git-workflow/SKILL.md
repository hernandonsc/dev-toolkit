---
name: git-workflow
description: Gerencia o fluxo de branches, worktrees e issues do GitHub seguindo o workflow documentado em git-workflow.md. Inclui criação de branches, sincronização, pull requests e limpeza de worktrees.
---

# Git Workflow

## Descrição

Esta skill gerencia o fluxo git completo do repositório, incluindo criação de branches, gerenciamento de worktrees para execução paralela de agentes, criação de issues e PRs, e limpeza pós-merge.

Baseado em `git-workflow.md`.

## Quando usar

- Para gerenciar branches e worktrees durante execução de waves
- Para criar issues no GitHub a partir de descrições
- Para abrir e gerenciar pull requests
- Para sincronizar worktrees e fazer merge

## Comandos

### Criar Issue no GitHub

```bash
/skill:git-workflow issue create "Título" "Descrição..."
```

Cria uma issue no repositório configurado com labels apropriadas.

### Comentar em Issue

```bash
/skill:git-workflow issue comment <issue-id> "Comentário..."
```

Adiciona um comentário informando progresso ou conclusão.

### Gerenciar Worktrees

```bash
# Criar worktree
/skill:git-workflow worktree create <issue-id>

# Listar worktrees ativas
/skill:git-workflow worktree list

# Fechar worktree (após merge aprovado)
/skill:git-workflow worktree close <issue-id>
```

### Pull Requests

```bash
# Abrir PR
/skill:git-workflow pr open <issue-id> [base-branch]

# Listar PRs abertos
/skill:git-workflow pr list
```

## Fluxo Típico

### Setup Inicial
```bash
git checkout main
git pull origin main
```

### Para cada Issue
```bash
# Criar branch e worktree
git branch feature/issue-123
git worktree add ../dev-toolkit-123 feature/issue-123

# Trabalhar na worktree
cd ../dev-toolkit-123
# ... implementação ...

# Commit e push
git add -A
git commit -m "issue-123: implementa notificação email"
git push origin feature/issue-123

# Comentar na issue parent
gh issue comment 42 --body "Implementado: feature/issue-123"
```

### Finalização
```bash
# Abrir PR
gh pr create --base main --head feature/issue-123 --title "..." --body "..."

# Após aprovação e merge:
git branch -d feature/issue-123
git worktree remove ../dev-toolkit-123
```

## Configuração

O repositório deve ter:
- `gh` CLI instalado e autenticado
- Permissão de push nas branches
- Git configurado com user.name e user.email

## Exemplos

```bash
# Listar worktrees ativas
/skill:git-workflow worktree list

# Criar issue e comentar após implementação
/skill:git-workflow issue create "Notificação Push" "Implementar..."
# ... implementação ...
/skill:git-workflow issue comment 42 "Feature concluída em feature/issue-42"
```
