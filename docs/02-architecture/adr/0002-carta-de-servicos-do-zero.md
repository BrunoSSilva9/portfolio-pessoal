# ADR 0002 — Carta de serviços concebida do zero

- Status: Aceita
- Data: 2026-12-23
- Responsável pela decisão: Bruno

## Contexto
A carta de serviços será concebida do zero, sem utilizar implementações anteriores como fonte ou referência.

## Decisão
A carta de serviços será concebida e desenvolvida integralmente do zero.

- Não recuperar a antiga branch.
- Não extrair nem reutilizar conteúdo do `dist/`.
- Não usar a implementação antiga (conteúdo, código, componentes, interface ou estrutura) como referência.

O `dist/` local pode ser mantido como artefato histórico. Recuperá-lo não é requisito nem dependência do projeto.

## O que esta decisão não define
Se a carta de serviços será uma experiência tecnicamente independente ou integrada à aplicação do portfólio. Essa questão fica para a fase de arquitetura, com análise de alternativas e ADR própria (ver ADR 0001).

## Consequências
- Os requisitos partem de `docs/01-product/SERVICES.md`, a validar com Bruno.
- Serviços, prazos, valores e condições de suporte só serão publicados depois de validados (princípio 7 do `PROJECT_BRIEF.md`).
