# Marketing Lendário

Squad reutilizável do método Cohort de Marketing da Academia Lendária.

## Escopo

O squad coordena pesquisa de mercado, avatar, concorrência, oferta, copy, funil, conteúdo, criativos, tráfego, dados e otimização. As skills completas do método estão em `skills/` e são a base portátil do pacote.

## Componentes

- `marketing-chief`: coordena o método e os gates.
- `research-specialist`: pesquisa, avatar, concorrência, tendências e oferta inicial.
- `offer-funnel-specialist`: oferta, copy, formatos de funil e recuperação.
- `creative-traffic-specialist`: identidade, conteúdo, criativos e mídia paga.
- `data-optimization-specialist`: coleta, painel, diagnóstico e retroalimentação.
- `tasks/`: entradas executáveis por etapa.
- `workflows/`: fluxo completo da pesquisa ao ciclo de dados.
- `skills/`: skills e regras compartilhadas portadas do Cohort.

## Uso em outro projeto

1. Copie `squads/marketing-lendario/` para o diretório `squads/` do projeto destino.
2. Instale ou sincronize as skills do squad para o runtime utilizado.
3. Crie um projeto em `projetos/{slug}/` e comece por `run-research`.
4. Execute as etapas na ordem definida em `workflows/wf-full-marketing-method.yaml`.

O squad não copia credenciais, `.env`, dados reais ou a pasta `projetos/`. Publicação, ativação de campanhas e decisões de orçamento continuam humanas.

## Fonte didática

O material bruto das Aulas 2 a 8 está em `docs/material-do-curso/`. Ele serve para consulta e não é carregado automaticamente em todos os projetos.

## Installation

This squad is installed locally in your project:

```
./squads/marketing-lendario/
```

## Validação

```bash
@squad-creator *validate-squad marketing-lendario
```

## License

UNLICENSED
