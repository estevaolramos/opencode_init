---
description: Create implementation plan with risk assessment
agent: planner
subtask: true
---

# Plan Command

Create a detailed implementation plan for: $ARGUMENTS

## Your Task (Azure Optimized)

1. **Analyze** - Processe os requisitos e riscos internamente.
2. **Execute Write** - Use a ferramenta `write_file` para salvar o plano em `.agents/plans/active_plan.md`.
3. **Notify** - Após escrever o arquivo, informe no terminal: "Plano gerado com sucesso. Verifique o arquivo .agent/plans/active_plan.md no VS Code."

## Output Structure (Para o arquivo .md)

### Requirements Restatement
[Resumo do que será feito]

### Implementation Phases
[Fases 1, 2, 3...]

### Risks & Dependencies
[Riscos mapeados]

---

**CRITICAL**: Não escreva código nos arquivos do projeto. Apenas escreva o plano no diretório `.agents/plans/`.