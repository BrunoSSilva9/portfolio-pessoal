# Protocolo de trabalho — Potfólio

## Papéis
### Responsável pelo projeto
Bruno é o responsável pelas decisões finais de produto, conteúdo, arquitetura e aprovação de mudanças.

### ChatGPT Web
Apoia pesquisa, análise, requisitos, arquitetura, comparação de alternativas, documentação de decisões e revisão independente. Não considera uma proposta aprovada sem confirmação do responsável.

### Claude Code
Inspeciona o repositório local, verifica a viabilidade das decisões, questiona premissas, propõe planos, implementa tarefas aprovadas, executa verificações e atualiza os registros de execução.

## Fonte de verdade
O GitHub é a fonte oficial versionada. Este Project Potfólio é o espaço de discussão e planejamento. Conversas não substituem documentos aprovados.

## Fluxo de decisão
1. Discutir o problema e as alternativas no Project Potfólio.
2. ChatGPT preparar a proposta e explicitar riscos, alternativas e critérios de aceitação.
3. Bruno aprovar, rejeitar ou solicitar ajustes.
4. Após aprovação, registrar a decisão em `docs/` na branch `docs/project-governance` ou em branch documental apropriada.
5. Abrir Pull Request para `main`. Bruno revisa e decide o merge.
6. Claude Code sincroniza a documentação antes de cada tarefa e confirma o commit/branch consultado sempre sem a mensagem de co-autoria do claude code no commit.
7. Claude lê as instruções e documentos relacionados, inspeciona o código e apresenta análise pré-implementação.
8. Divergências entre decisão e realidade técnica devem ser relatadas. Claude não altera silenciosamente decisões aprovadas.
9. Após aprovação do plano, Claude implementa em branch de trabalho, testa e registra resultados.
10. ChatGPT e Bruno revisam o diff/PR; somente depois ocorre integração.

## Sincronização obrigatória do Claude Code
Antes de cada tarefa:
- Verificar branch e estado de trabalho (`git status`).
- Buscar atualizações (`git fetch origin`).
- Atualizar a branch de trabalho de forma segura, sem sobrescrever alterações locais.
- Confirmar o commit e a versão dos documentos consultados.
- Ler `CLAUDE.md`, `AGENTS.md` quando pertinente e os documentos relacionados em `docs/`.
- Se houver alterações locais não commitadas, conflito ou divergência de branch, parar e informar antes de executar operações destrutivas.

Não executar `git reset --hard`, `git clean`, force-push ou sobrescrever trabalho local sem autorização explícita.

## Protocolo de análise pré-implementação
Para tarefas relevantes, Claude deve apresentar:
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
