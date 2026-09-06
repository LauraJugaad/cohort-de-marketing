# Cohort de Marketing — instruções para o agente (Codex e afins)

Este repositório é o material do Cohort de Marketing (Academia Lendária). O trabalho acontece por **skills**: comandos prontos que executam uma etapa do funil.

## Onde as skills vivem

Todas as skills canônicas estão em **`.claude/skills/{nome}/SKILL.md`** (uma pasta por skill, com scripts e KBs dentro). A pasta **`.agents/skills/` é um espelho literal** para o Codex carregar as mesmas skills; não edite divergindo dela. Quando o usuário digitar `@{nome}`, `/{nome}` ou pedir pela skill por extenso (ex.: "roda o comecar", "quero o offerbook"), **leia o arquivo `.claude/skills/{nome}/SKILL.md` e execute-o fielmente**, incluindo os arquivos compartilhados que ele referencia em `.claude/skills/_shared/`.

## O primeiro comando

O aluno sempre começa por **`comecar`** (`.claude/skills/comecar/SKILL.md`): prepara o ambiente (git, chave do Apify no `.env`, atalhos) e aponta a primeira skill do funil. Se o usuário parecer perdido ou o ambiente der erro, execute essa skill.

Na ponte da Aula 2 para a Aula 3, o aluno usa somente **`/iniciar-trafego`**. A skill descobre ou seleciona o projeto por identidade, chama internamente o worker `/iniciar-studio`, sincroniza antes de qualquer decisão de interface e faz uma única pergunta: **“Quer abrir?”**. Nunca pergunte se quer sincronizar nem instrua um segundo comando para iniciar o Studio.

## Skills disponíveis

`comecar` · `avatar-funil` · `espiao-do-concorrente` · `trend-hunting` · `swipe-file` · `offerbook` · `design-md` · `metodo-funil` · `copy-funil` · `quiz-funil` · `webinario-funil` · `vsl-funil` · `advertorial-funil` · `lancamento-funil` · `pagina-vendas-funil` · `email-funil` · `whatsapp-funil` · `conteudo-funil` · `criativos-funil` · `mockup-produto-funil` · `bonus-funil` · `backend-funil` · `recuperacao-funil` · `cro-funil` · `status-funil` · `iniciar-trafego` · `iniciar-studio` · `zelador` · `briefista` · `estruturador` · `ads-creative-factory` · `leitor-de-metricas` · `diagnosticador` · `analista-de-dados` · `coletor-de-dados` · `board-de-especialistas` · `painel-de-dados` · `retroalimentacao` · `gestor-de-campanhas`

## Identidade do cliente — LEI (leia antes de qualquer entregável)

Regra inegociável deste repositório, acima de qualquer default de skill:

- **Quem vende:** Agência Regina Jugaad — não a Jugaad Instalações Elétricas.
- **O produto:** Sol Di9:1tal (grafia literal).
- **Quem compra:** o integrador solar (B2B) — não dono de casa, não consumidor final.

O nicho é solar, então o default de qualquer IA é falar com o consumidor final ("economize na conta de luz"). Está errado. A dor do integrador é captação de clientes e previsibilidade de vendas. Se o avatar sair errado, o funil inteiro fala com o público errado.

Perfil do Projeto fixo: `Tipo de oferta: b2b` · `Quem opera: agência` · `Voz: marca`.

Regra completa e checagem obrigatória: `.claude/skills/_shared/identidade-do-cliente.md`.

## Regras gerais (valem em qualquer agente)

- Todo o trabalho de um projeto vive em `projetos/{slug}/` — o estado são os ARQUIVOS, não o chat.
- Português com acentuação correta, sem emoji nos entregáveis.
- Nunca prometa que um HTML "abre sozinho": entregue o caminho do arquivo + como abrir no sistema do aluno (regra completa em `.claude/skills/_shared/nunca-travar.md`).
- Siga as regras compartilhadas de `.claude/skills/_shared/` (identidade do cliente, perfil do projeto, entrega padrão, Book do Funil, pendências).

---

<!-- AIOX-MANAGED SECTIONS -->
<!-- These sections are managed by AIOX. Edit content between markers carefully. -->
<!-- Your custom content above will be preserved during updates. -->

<!-- AIOX-MANAGED-START: core -->
## Core Rules

1. Siga a Constitution em `.aiox-core/constitution.md`
2. Priorize `CLI First -> Observability Second -> UI Third`
3. Trabalhe por stories em `docs/stories/`
4. Nao invente requisitos fora dos artefatos existentes
<!-- AIOX-MANAGED-END: core -->

<!-- AIOX-MANAGED-START: quality -->
## Quality Gates

- Rode `npm run lint`
- Rode `npm run typecheck`
- Rode `npm test`
- Atualize checklist e file list da story antes de concluir
<!-- AIOX-MANAGED-END: quality -->

<!-- AIOX-MANAGED-START: codebase -->
## Project Map

- Core framework: `.aiox-core/`
- CLI entrypoints: `bin/`
- Shared packages: `packages/`
- Tests: `tests/`
- Docs: `docs/`
<!-- AIOX-MANAGED-END: codebase -->

<!-- AIOX-MANAGED-START: commands -->
## Common Commands

- `npm run sync:ide`
- `npm run sync:ide:check`
- `npm run sync:skills:codex`
- `npm run sync:skills:codex:global` (opcional; neste repo o padrao e local-first)
- `npm run validate:structure`
- `npm run validate:agents`
<!-- AIOX-MANAGED-END: commands -->

<!-- AIOX-MANAGED-START: shortcuts -->
## Agent Shortcuts

Preferencia de ativacao no Codex CLI:
1. Use `/skills` e selecione `aiox-<agent-id>` vindo de `.codex/skills` (ex.: `aiox-architect`)
2. Se preferir, use os atalhos abaixo (`@architect`, `/architect`, etc.)

Interprete os atalhos abaixo carregando o arquivo correspondente em `.aiox-core/development/agents/` (fallback: `.codex/agents/`), renderize o greeting via `generate-greeting.js` e assuma a persona ate `*exit`:

- `@architect`, `/architect`, `/architect.md` -> `.aiox-core/development/agents/architect.md`
- `@dev`, `/dev`, `/dev.md` -> `.aiox-core/development/agents/dev.md`
- `@qa`, `/qa`, `/qa.md` -> `.aiox-core/development/agents/qa.md`
- `@pm`, `/pm`, `/pm.md` -> `.aiox-core/development/agents/pm.md`
- `@po`, `/po`, `/po.md` -> `.aiox-core/development/agents/po.md`
- `@sm`, `/sm`, `/sm.md` -> `.aiox-core/development/agents/sm.md`
- `@analyst`, `/analyst`, `/analyst.md` -> `.aiox-core/development/agents/analyst.md`
- `@devops`, `/devops`, `/devops.md` -> `.aiox-core/development/agents/devops.md`
- `@data-engineer`, `/data-engineer`, `/data-engineer.md` -> `.aiox-core/development/agents/data-engineer.md`
- `@ux-design-expert`, `/ux-design-expert`, `/ux-design-expert.md` -> `.aiox-core/development/agents/ux-design-expert.md`
- `@squad-creator`, `/squad-creator`, `/squad-creator.md` -> `.aiox-core/development/agents/squad-creator.md`
- `@aiox-master`, `/aiox-master`, `/aiox-master.md` -> `.aiox-core/development/agents/aiox-master.md`
<!-- AIOX-MANAGED-END: shortcuts -->
