# Documentação do projeto Potfólio

Esta pasta reúne a fonte oficial de contexto, requisitos, decisões e estado do projeto.

## Como navegar

- `00-project/PROJECT_BRIEF.md`: visão geral e contexto.
- `00-project/WORKFLOW.md`: protocolo de colaboração entre o responsável, o ChatGPT e o Claude Code (sincronização, aprovação, commits).
- `01-product/PORTFOLIO.md`: objetivo e escopo do portfólio profissional.
- `01-product/SERVICES.md`: objetivo e escopo da carta de serviços.
- `02-architecture/adr/0001-two-independent-experiences.md`: duas experiências com públicos e jornadas próprios (aceita).
- `02-architecture/adr/0002-carta-de-servicos-do-zero.md`: a carta de serviços será concebida do zero (aceita).
- `03-design/IDENTIDADE_VISUAL.md`: fonte oficial e regras de uso da identidade `o_garotodev`.
- `05-implementation/CURRENT_STATUS.md`: situação conhecida e próximos passos.
- `legacy/`: documentos históricos, **sem autoridade** (por exemplo, a especificação do "Codex do Mago").

## Quem decide

Só Bruno aprova decisões de produto, conteúdo, identidade, arquitetura e implementação. Conversas, propostas e análises de agentes (ChatGPT, Claude Code ou outros) não são decisões. Uma hipótese de auditoria também não é, até ser aprovada.

Uma decisão aprovada deve ser registrada nesta pasta, em branch `docs/*` com Pull Request revisado por Bruno.

## Precedência das fontes

Quando duas fontes discordarem, vale a de número menor:

1. **Instrução explícita de Bruno** na tarefa em curso. Se ela mudar uma decisão duradoura, o agente aponta o conflito e a decisão deve ser registrada aqui.
2. **Decisões aprovadas registradas em `docs/`**: ADRs, requisitos e `WORKFLOW.md`.
3. **Identidade visual:** o repositório `BrunoSSilva9/o_garotodev`, com a hierarquia interna dele (logos > Manual v2.0 > tokens > biblioteca React). Ver `03-design/IDENTIDADE_VISUAL.md`. Vale para assuntos de marca, não para produto nem arquitetura do portfólio.
4. **Instruções operacionais:** `CLAUDE.md` e o `AGENTS.md` da raiz.
5. **Código da `main`:** retrato do estado atual, não especificação.
6. **`docs/legacy/`:** histórico, sem autoridade.

Em caso de conflito, não escolher em silêncio: registrar a divergência, com evidência, e pedir que Bruno resolva.

Documentos de arquitetura e implementação devem refletir o estado verificado do repositório, não suposições.
