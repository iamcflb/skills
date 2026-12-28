# Skills — iamcflb

Este repositório concentra as skills especializadas que o agente deve ler e seguir antes de executar tarefas.

## Skills disponíveis

| Skill | Local | Descrição |
|-------|-------|-----------|
| Radar e Memória | `radar-memoria/SKILL.md` | Memória viva entre sessões + catálogo navegável (radar) para evitar perda de contexto |

## Como adicionar uma nova skill

Cada skill fica em sua própria pasta com um arquivo `SKILL.md`:

```
skills/
  <nome-da-skill>/
    SKILL.md      # instruções completas da skill
    (opcional) recursos adicionais
```

O agente deve ler o `SKILL.md` de qualquer skill relevante antes de começar a tarefa.
