---
name: wave-orchestrator
description: Orquestra a execução de agentes em waves (paralelo/serial) com prompts específicos, gerenciamento de worktrees git, e comentários nas issues parent após conclusão.
---

# Wave Orchestrator

## Descrição

Esta skill implementa a **orquestração de waves** — um sistema de execução de agentes onde tarefas são organizadas em ondas de execução paralela ou serial, cada uma com prompts específicos para cada agente.

Baseado no workflow descrito em `git-workflow.md`.

## Quando usar

- Após decompor um PRD em issues com `/skill:skill-to-issue`
- Quando você precisa executar múltiplas tarefas em paralelo com agentes
- Para gerenciar worktrees git e evitar conflitos entre implementações paralelas
- Para coordenar o ciclo completo: implementação → commit → feedback na issue parent

## Conceitos

### Waves
Uma **wave** é um conjunto de tarefas que podem ser executadas em paralelo. Ondas sequenciais dependem da conclusão da onda anterior.

```
Wave 1 ──┬── Tarefa A (paralelo)
          └── Tarefa B (paralelo)

Wave 2 ──┬── Tarefa C (paralelo, depende de A e B)
          └── Tarefa D (paralelo, depende de B)

Wave 3 ──└── Tarefa E (serial, depende de C e D)
```

### Worktrees
Cada agente executa em uma **git worktree** isolada para evitar conflitos de arquivos.

## Fluxo

### 1. Iniciar Orquestração

```bash
/skill:wave-orchestrator
```

O agente carrega as waves geradas pelo `skill-to-issue`.

### 2. Para Cada Wave

#### Wave Paralela
Para cada tarefa na wave, o orquestrador:
1. Cria uma **git worktree** isolada:
   ```bash
   git branch feature/[issue-id]
   git worktree add ../[repo]-[issue-id] feature/[issue-id]
   ```
2. Dispara o agente com o **prompt específico** da tarefa
3. Cada worktree é independente — sem conflitos entre agentes

#### Wave Serial
1. Executa as tarefas sequencialmente
2. Cada uma pode usar a worktree anterior ou criar uma nova

### 3. Pós-Execução

Após cada tarefa concluída:
1. Commit e push das alterações na worktree
2. Comentário na **issue parent** (a issue raiz do PRD):
   ```
   Concluído: [link da worktree/PR]
   Resumo: o que foi feito
   ```
3. Se aprovado, merge e fechamento da worktree:
   ```bash
   cd ../[repo]-[issue-id]
   git add -A && git commit -m "[issue-id]: descrição"
   git push origin feature/[issue-id]
   gh pr create --fill
   # Após aprovação:
   git worktree remove ../[repo]-[issue-id]
   git branch -d feature/[issue-id]
   ```

### 4. Notificar Issue Parent

Sempre que uma worktree é concluída e comitada, o agente adiciona um **comentário na issue mãe** (a issue inicial do PRD), referenciando o que foi implementado.

## Estrutura de Waves Esperada

```yaml
waves:
  - wave: 1
    type: parallel
    tasks:
      - id: "issue-123"
        prompt: "Implemente o modelo de dados..."
        agent_type: builder
      - id: "issue-124"
        prompt: "Configure a infraestrutura..."
        agent_type: builder
  - wave: 2
    type: parallel
    tasks:
      - id: "issue-125"
        prompt: "Implemente o serviço de email..."
        agent_type: builder
        depends_on: ["issue-123"]
  - wave: 3
    type: serial
    tasks:
      - id: "issue-126"
        prompt: "Implemente a UI do dashboard..."
        agent_type: builder
        depends_on: ["issue-125"]
```

## Regras Importantes

1. **Worktrees isoladas** — cada agente na mesma wave tem sua própria worktree
2. **Dependências respeitadas** — ondas só começam quando as anteriores terminam
3. **Notificação na issue parent** — toda conclusão comenta na issue raiz
4. **Rollback** — se uma tarefa falha, a wave para e reporta o erro
5. **Aprovação necessária** — worktrees só são fechadas após validação

## Contexto

- `docs/prd/*.md` — PRD referência
- Issues do GitHub — para status e comentários
- Git branches e worktrees — para isolar execução

## Exemplo

```bash
# Após skill-to-issue ter gerado as waves
/skill:wave-orchestrator

# O orquestrador automaticamente:
# 1. Lê as issues e waves
# 2. Cria worktrees para cada agente
# 3. Executa os prompts em paralelo/serial
# 4. Comenta na issue parent ao concluir
```
