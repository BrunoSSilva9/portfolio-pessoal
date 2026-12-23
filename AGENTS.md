# AGENTS.md

Instruções para agentes de IA neste repositório (Portfólio de Bruno Santos, em reconstrução).

**Este arquivo não contém a especificação do projeto.** Antes de qualquer tarefa, leia:

1. `CLAUDE.md`: regras de trabalho, comandos e estado técnico verificado.
2. `docs/README.md`: índice da documentação e precedência das fontes de decisão.
3. `docs/00-project/WORKFLOW.md`: sincronização, aprovação e registro.

Regras que valem para qualquer agente:

- A fase atual é de **auditoria e reconciliação documental**. Não implemente, redesenhe, refatore nem altere a arquitetura sem aprovação explícita de Bruno para aquele escopo.
- Só Bruno aprova decisões e implementações. Propostas de agentes, inclusive do ChatGPT e do Claude, não são decisões.
- Identidade visual: a fonte oficial é o repositório `BrunoSSilva9/o_garotodev` (ver `docs/03-design/IDENTIDADE_VISUAL.md`). Nunca redesenhe nem altere a coruja ou os logotipos.
- Não inclua `Co-Authored-By: Claude` nem "Generated with Claude Code" em commits ou descrições de PR.

A especificação antiga do "Codex do Mago" está em `docs/legacy/AGENTS-codex-do-mago.md`. Ela é **histórica e não tem autoridade**.
