---
task: Optimize with Data
responsavel: "@data-optimization-specialist"
responsavel_type: agent
atomic_layer: task
Entrada: |
  - project_slug: Identificador do projeto
  - period: Período de análise
Saida: |
  - optimization_artifacts: Dados coletados, painel, leitura, diagnóstico e retroalimentação
Checklist:
  - "[ ] Coletar dados sem PII"
  - "[ ] Ler sentimento e especialistas"
  - "[ ] Renderizar ou atualizar painel"
  - "[ ] Comparar realizado e planejado"
  - "[ ] Escolher uma alavanca"
  - "[ ] Retroalimentar avatar e copy"
---

# Ciclo de dados

Use `analista-de-dados` como porta de entrada. O fluxo é coleta → board → painel → retroalimentação, com `gestor-de-campanhas` comparando o realizado ao planejamento. Diferencie sempre Real de Estimado.
