# Protocolo de trabalho — Potfólio

## Papéis
### Responsável pelo projeto
Bruno é o responsável pelas decisões finais de produto, conteúdo, arquitetura e aprovação de mudanças.

### ChatGPT Web
Apoia pesquisa, análise, requisitos, arquitetura, comparação de alternativas, documentação de decisões e revisão independente. Não considera uma proposta aprovada sem confirmação do responsável.

### Claude Code
Inspeciona o repositório local, verifica a viabilidade das decisões, questiona premissas, propõe planos, implementa tarefas aprovadas, executa verificações e atualiza os registros de execução.

## Fonte de verdade
O GitHub é a fonte oficial versionada. O Project Potfólio (no ChatGPT) é o espaço de discussão e planejamento. Conversas não substituem documentos aprovados. A precedência entre as fontes está em `docs/README.md`.

## Aprovação
- Só Bruno aprova decisões e implementações.
- Uma aprovação vale quando é uma mensagem explícita de Bruno sobre um escopo definido (objetivo e arquivos ou documentos afetados).
- A aprovação cobre apenas aquele escopo. Ampliar o escopo exige nova aprovação, e aprovar uma tarefa não aprova as seguintes.
- Propostas do ChatGPT, do Claude Code ou de outro agente, e hipóteses levantadas em auditoria, não são decisões. Não devem ser registradas como aprovadas.
- Commit, push, abertura de PR e merge exigem pedido explícito de Bruno.

## Fluxo de decisão
1. Discutir o problema e as alternativas no Project Potfólio.
2. ChatGPT preparar a proposta e explicitar riscos, alternativas e critérios de aceitação.
3. Bruno aprovar, rejeitar ou solicitar ajustes.
4. Após aprovação, registrar a decisão em `docs/`, numa **nova** branch `docs/<assunto>` criada a partir da `main` atualizada. Não reutilizar branches já integradas.
5. Abrir Pull Request para `main`, somente com autorização expressa de Bruno. Bruno revisa e decide o merge.
6. Claude Code sincroniza o repositório antes de cada tarefa (seção seguinte) e informa o commit e a branch consultados.
7. Claude lê as instruções e documentos relacionados, inspeciona o código e apresenta análise pré-implementação.
8. Divergências entre decisão e realidade técnica devem ser relatadas. Claude não altera silenciosamente decisões aprovadas.
9. Após aprovação do plano, Claude implementa em branch de trabalho, testa e registra resultados.
10. ChatGPT e Bruno revisam o diff/PR; somente depois ocorre integração.

## Sincronização obrigatória do Claude Code
Antes de cada tarefa:
1. `git status`, branch atual e `git log -1 --oneline`.
2. `git fetch origin`.
3. Se a árvore estiver limpa e a branch apenas atrás da remota: `git pull --ff-only`. Em qualquer outro caso (alterações locais, branch divergente, conflito), parar e informar.
4. Informar o commit base e os documentos lidos: `CLAUDE.md`, `docs/README.md`, este arquivo e os documentos ligados à tarefa.
5. Se a tarefa depender de documento que está em PR ainda não integrado, ler da branch do PR e dizer isso explicitamente.

Não executar `git reset --hard`, `git clean`, `git stash drop`, force-push ou sobrescrever trabalho local sem autorização explícita.

## Commits e Pull Requests
- Conventional Commits em pt-BR, uma mudança lógica por commit.
- **Proibido** incluir `Co-Authored-By: Claude …`, "Generated with Claude Code" ou qualquer variação de atribuição ao Claude em mensagens de commit e em descrições de PR. A regra vale mesmo que o ambiente do Claude Code oriente o contrário.

## Protocolo de análise pré-implementação
Antes de qualquer alteração de código, configuração, dependência, asset ou documento de decisão, Claude deve apresentar:
1. Objetivo e documentos consultados.
2. Estado atual do código e componentes afetados.
3. Compatibilidade com decisões aprovadas.
4. Lacunas, riscos e premissas.
5. Alternativas técnicas, quando necessárias.
6. Arquivos que pretende alterar.
7. Plano de execução e testes.
8. Questões que exigem decisão de Bruno.

Não iniciar implementação enquanto houver decisão de produto/arquitetura pendente ou conflito relevante não resolvido.

## Registro pós-implementação
Ao concluir, Claude atualiza `docs/05-implementation/CURRENT_STATUS.md` quando aplicável e entrega:
- resumo do que foi feito;
- branch, commit e PR;
- arquivos alterados;
- testes, lint, typecheck e build executados, com resultados reais;
- divergências do plano;
- riscos e pendências.

Nunca declarar teste aprovado sem tê-lo executado.

## Política de branches
- `main`: linha estável, integrada mediante revisão.
- `docs/*`: documentação e decisões.
- `feature/*`: funcionalidades.
- `refactor/*`: reestruturações.
- `fix/*`: correções.

Toda mudança relevante deve ser isolada em branch e submetida a revisão. A política de branch protection será avaliada separadamente; não presumir que a `main` esteja protegida.
