# Project Brief — Potfólio

## Identificação
- Projeto: Potfólio pessoal de Bruno Santos.
- Repositório: `BrunoSSilva9/portfolio-pessoal`.
- Branch estável: `main`.
- Idioma de trabalho e documentação: português brasileiro.

## Visão
Reconstruir a presença digital profissional em duas experiências independentes, mantendo o repositório existente como ponto de partida e evitando recomeçar sem necessidade.

### Experiência A — Portfólio profissional
Apresentar trajetória, competências, projetos, experiência, formação, produção acadêmica, reconhecimentos e presença na imprensa para recrutadores, empresas, instituições acadêmicas e comunidade técnica.

### Experiência B — Carta de serviços
Apresentar serviços profissionais, trabalhos entregues, estudos de caso, processo de trabalho e canais para solicitação de orçamento a potenciais clientes.

## Princípios
1. As duas experiências devem ter objetivos, públicos e jornadas próprios.
2. Conteúdo, identidade e componentes podem ser compartilhados quando houver benefício real, sem forçar uma experiência única.
3. A estrutura técnica final (monorepo, duas aplicações, domínios e estratégia de deploy) permanece em avaliação até auditoria técnica.
4. Preservar a identidade oficial `o_garotodev` e o símbolo da coruja sem redesenhá-lo ou alterá-lo. A fonte oficial é o repositório `BrunoSSilva9/o_garotodev` (ver `docs/03-design/IDENTIDADE_VISUAL.md`).
5. Não manter a linguagem visual “Codex do Mago” como direção do redesign.
6. Priorizar credibilidade, clareza, acessibilidade, desempenho, segurança e manutenção.
7. Não anunciar serviços, resultados, prêmios ou competências sem evidência suficiente.

## Contexto técnico inicial
A branch `main` já contém uma aplicação React/TypeScript/Vite com a identidade legada "Codex do Mago". A especificação antiga foi movida para `docs/legacy/AGENTS-codex-do-mago.md` e não tem autoridade. O `CLAUDE.md` registra o estado técnico verificado. O código existente é ponto de partida, não uma especificação imutável.

## Contexto de conteúdo conhecido
- Formação em Sistemas de Informação na Unifesspa; conclusão e colação previstas para março de 2027.
- Atuação na Exception Jr e participação no PET Saúde Digital — Unifesspa.
- Projeto PAPSE/APSIA, com foco em gestão de acompanhamento psicológico estudantil, segurança, controle de acesso e privacidade.
- Reconhecimentos da equipe Byte Norte: 2º lugar no eixo turismo do Start no Futuro / Hackathon Smart City em Canaã dos Carajás e participação premiada no hackathon do Tribunal de Justiça do Pará.
- Publicações, resultados e reportagens deverão ser conferidos com fontes primárias antes de publicação.

## Fora de escopo nesta fase
- Implementar a nova arquitetura ou redesenhar telas antes de concluir a auditoria e aprovar a arquitetura.
- Recuperar ou reutilizar a antiga página freelancer. Por decisão de Bruno (ADR 0002), a carta de serviços será concebida e desenvolvida do zero. Nenhum conteúdo, código, componente, interface ou estrutura da implementação antiga será usado, nem como referência.
