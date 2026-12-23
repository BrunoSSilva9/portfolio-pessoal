# Estado atual do projeto

Última atualização documental: 2026-12-22

## Situação
- [x] Decisão de produto: duas experiências digitais independentes.
- [x] Decisão de governança: GitHub como fonte oficial versionada.
- [x] Fluxo escolhido: branch documental + Pull Request.
- [x] Sincronização escolhida: Claude Code verifica e sincroniza antes de cada tarefa.
- [ ] Publicar esta documentação no GitHub.
- [ ] Revisar e atualizar `CLAUDE.md` sem perder instruções técnicas válidas.
- [ ] Auditar `AGENTS.md` e reconciliar instruções antigas.
- [ ] Auditoria atualizada do código e da configuração de deploy.
- [ ] Recuperar/reconstruir requisitos da antiga página freelancer.
- [ ] Decidir arquitetura técnica das duas experiências.

## Próximo passo
Integrar a documentação inicial em `docs/project-governance` e abrir Pull Request para `main`. Depois, Claude Code deve revisar os documentos e o estado real do repositório antes de propor a próxima etapa.

## Limitações conhecidas
A integração GitHub usada pelo ChatGPT conseguiu ler o repositório, mas a criação de branch foi recusada com HTTP 403 (`Resource not accessible by integration`). A documentação ainda não foi publicada.
