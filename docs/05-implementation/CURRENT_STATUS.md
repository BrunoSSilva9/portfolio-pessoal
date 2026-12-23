# Estado atual do projeto

Última atualização documental: 2026-12-23. Commit base: `f609f4f`, branch `docs/reconciliar-instrucoes`.

## Fase atual
Auditoria e reconciliação documental. Nenhuma implementação, redesign, refatoração ou mudança de arquitetura está autorizada.

## Situação
- [x] Decisão de produto: duas experiências com públicos e jornadas próprios (ADR 0001).
- [x] Decisão de governança: GitHub como fonte oficial versionada.
- [x] Fluxo escolhido: branch documental + Pull Request.
- [x] Sincronização: Claude Code verifica e sincroniza antes de cada tarefa.
- [x] Documentação inicial publicada no GitHub (PR #1, merge `f609f4f`).
- [x] Auditoria de governança, instruções e estado do código (2026-12-23).
- [x] Decisão: carta de serviços concebida do zero, sem recuperar a antiga página freelancer (ADR 0002).
- [x] Decisão: o repositório `BrunoSSilva9/o_garotodev` é a fonte oficial da identidade visual, com regras de uso (`docs/03-design/IDENTIDADE_VISUAL.md`).
- [ ] Revisar e aprovar a reconciliação documental (branch `docs/reconciliar-instrucoes`): novo `CLAUDE.md`, `AGENTS.md` curto, especificação antiga em `docs/legacy/`, `WORKFLOW.md`, precedência das fontes.
- [ ] Decidir a arquitetura técnica das duas experiências (ADR própria). Avaliar, no mínimo: uma aplicação com experiências separadas por rotas; aplicações independentes; outras alternativas justificadas. Incluir o uso da identidade oficial e do Design System, sem pressupor incorporação integral da biblioteca React.
- [ ] Propor a seleção de assets da identidade e a estratégia de integração.
- [ ] Definir os requisitos da carta de serviços (`docs/01-product/SERVICES.md`).

## Estado técnico verificado (2026-12-23)
- `npx tsc -p tsconfig.json --noEmit`: passou.
- `npm run lint`: 12 erros pré-existentes.
- `npm test`: 5/5 passando.
- `npm run build`: não executado, por decisão desta fase.

## Pendências registradas na auditoria (não autorizadas para correção)
- O código usa a identidade legada "Codex do Mago" e grafa a marca `ogarotodev`, sem sublinhado.
- `index.html`, `sitemap.xml` e `robots.txt` apontam para `brunosantos.dev`, domínio não decidido. O `og-image.png` referenciado não existe em `public/`.
- O link "Baixar CV" aponta para `/cv-bruno-santos.pdf`, que não existe.
- O `README.md` da raiz descreve o "Codex do Mago", com stack, deploy e URL de clone desatualizados, e afirma conformidade com o eMAG 3.1 sem avaliação registrada.
- O `vercel.json` não tem Content-Security-Policy e usa o header obsoleto `X-XSS-Protection`.
- Há JSONs de Lighthouse e `tsconfig.tsbuildinfo` versionados na raiz. O `tsconfig.json` não referencia `tsconfig.app.json` nem `tsconfig.node.json`.
- A `main` não tem proteção de branch, e o Vercel publica a cada push nela.

## Próximo passo
Bruno revisa a branch `docs/reconciliar-instrucoes`. Depois da aprovação e de pedido explícito, faz-se commit e PR para `main`. Em seguida, preparar a análise de alternativas de arquitetura.

## Limitações conhecidas
- A integração GitHub do ChatGPT lê o repositório, mas não cria branches (HTTP 403, `Resource not accessible by integration`).
- O ambiente local do Claude Code não tem o `gh` instalado. O acesso ao GitHub é feito pelo `git` com as credenciais locais.
