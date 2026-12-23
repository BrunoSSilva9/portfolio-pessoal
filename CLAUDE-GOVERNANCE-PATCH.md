# Bloco a incorporar ao CLAUDE.md existente

> Integrar este bloco ao início do `CLAUDE.md`; não substituir as instruções técnicas já existentes sem auditoria.

## Governança do projeto Potfólio

A fonte oficial de decisões e requisitos aprovados é a documentação versionada em `docs/`. Antes de qualquer tarefa, leia `docs/00-project/WORKFLOW.md` e os documentos específicos relacionados à tarefa. Leia também `AGENTS.md` quando a tarefa envolver regras técnicas ou de interface, verificando se suas orientações ainda correspondem ao código e às decisões atuais.

O projeto está em processo de reconstrução. A identidade visual antiga “Codex do Mago” descreve o estado legado, não a direção aprovada para o redesign. A identidade oficial `ogarotodev` e a coruja não devem ser redesenhadas ou alteradas sem autorização explícita.

As decisões aprovadas por Bruno prevalecem sobre sugestões dos agentes. Se encontrar contradição, inviabilidade ou risco, interrompa a implementação e apresente evidências, alternativas e consequências. Não altere silenciosamente requisitos ou decisões.

Antes de cada tarefa, verifique `git status`, `git fetch origin`, sincronize com segurança, confirme branch/commit e leia os documentos pertinentes. Nunca descarte alterações locais nem execute operações destrutivas sem autorização explícita.

Para tarefas relevantes, apresente análise pré-implementação e plano antes de codificar. Após implementar, execute as verificações aplicáveis e registre resultados reais, branch, commit, arquivos alterados, divergências e pendências em `docs/05-implementation/CURRENT_STATUS.md`.
