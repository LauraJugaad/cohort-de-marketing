---
task: Run Full Marketing Method
responsavel: "@marketing-chief"
responsavel_type: agent
atomic_layer: task
Entrada: |
  - project_slug: Identificador do projeto
  - niche_or_product: Nicho ou produto
  - objective: Objetivo do projeto
Saida: |
  - project_system: Artefatos completos e estado da próxima etapa
Checklist:
  - "[ ] Pesquisa concluída"
  - "[ ] Oferta e copy fundacional aprovadas"
  - "[ ] Funil e ativos gerados"
  - "[ ] Tráfego validado e controlado"
  - "[ ] Dados lidos e retroalimentados"
---

# Método completo

Orquestre `run-research`, `build-offer-funnel`, `create-marketing-assets`, `launch-and-measure` e `optimize-with-data`. Pare em cada gate quando faltar um artefato obrigatório e registre a pendência no projeto.
