# Identidade visual — o_garotodev

Última atualização: 2026-12-23

## Fonte oficial

| Fonte | Papel | Referência consultada |
|---|---|---|
| Repositório `BrunoSSilva9/o_garotodev` (privado) | **Fonte oficial e prioritária** | `main` em `85475da` (2026-12-22) |
| Pasta do Drive "o_garotodev - Identidade Visual" (`1xnDJe48LiMMxmFu0dr-QfGG0qC3y_2Pv`) | Acervo complementar: editáveis, documentos e materiais adicionais | consultada em 2026-12-23 |

O projeto de identidade está concluído. **Não deve ser reaberto nem modificado** em função do trabalho no portfólio.

A marca é **o_garotodev** (com sublinhado), com a coruja angular v2.0. Dentro do projeto de identidade vale a hierarquia do guia de utilização (seção 3): logos oficiais > Manual v2.0 > `design-tokens.json` > biblioteca React e abertura.

## Regras de utilização (decididas por Bruno em 2026-12-23)

1. Não redesenhar, recriar, modificar ou substituir o símbolo oficial da coruja.
2. Não alterar os logotipos oficiais, suas proporções ou sua construção.
3. Consultar o Manual de Identidade Visual v2.0 antes de propor qualquer aplicação da marca.
4. Tratar os tokens oficiais como fonte de verdade para cores, tipografia, espaçamentos e demais decisões cobertas pelo Design System.
5. Consultar a biblioteca React antes de propor a criação de componentes equivalentes.
6. Avaliar a animação de abertura existente antes de propor seu uso no portfólio.
7. Respeitar as especificações de acessibilidade e de movimento reduzido.
8. Não copiar indiscriminadamente os arquivos do projeto de identidade para este repositório. A seleção de assets e a estratégia de integração serão propostas depois, para aprovação.

Se um material não estiver acessível, informar exatamente o que falta e pedir só o necessário. Nunca substituir um arquivo oficial por versão improvisada.

## Onde está cada material (no repositório `o_garotodev`)

Apenas para localização. Não é uma seleção aprovada para uso.

| Material | Caminho |
|---|---|
| Logos para sites e apps (fundo transparente) | `01 — Logos (SVG)/distribuicao/transparentes/` |
| Favicons e ícones de app | `01 — Logos (SVG)/distribuicao/favicons/` |
| Manual v2.0 (o `.md` é a fonte; há `.docx` e `.pdf`) | `02 — Manual de identidade/` |
| Abertura animada aprovada | `03 — Animação/abertura-portfolio/` e componente `OwlIntro` |
| Tokens (fonte única, v1.1.0) | `04 — Design System/tokens/design-tokens.json` |
| CSS e preset Tailwind gerados | `04 — Design System/gerado/` |
| Biblioteca React (17 componentes, React 19 + TS + Vite, CSS Modules) | `05 — Componentes React/src/design-system/` |
| Fontes (Urbanist, Inter, JetBrains Mono, Michroma; OFL) | `_recursos/fontes/` |
| Guia de uso: qual arquivo usar para cada caso | `07 — Guia de utilização e manutenção.md`, seção 4 |

## Divergências observadas entre GitHub e Drive (2026-12-23)

São registro, não correção. Nada foi alterado em nenhuma das duas fontes.

- **Animação "v2" só no Drive:** `03 — Animação/animacao-logo-o_garotodev-v2.html` e `_v2.0/animacao-logo-com-assinatura.html` não estão no repositório. O próprio guia já registra isso como lacuna L1.
- **Animação v1 com conteúdo diferente:** `animacao-logo-o_garotodev.html` tem 7.122 bytes no GitHub e 9.353 no Drive. O conteúdo não foi comparado.
- **Manual v2.0 em `.md` só no GitHub:** no Drive, a pasta do Manual tem o `.docx` e o `.pdf` (mesmos tamanhos do GitHub), mas não o `.md`, que o README aponta como fonte.
- **Manual v1:** o nome difere (`o_garotodev - Manual…` no Drive, `o_garotodev — Manual…` no GitHub), com tamanho igual.
- **Raiz:** `RECUPERACAO.md`, `_recursos/` e `docs/` não aparecem na raiz do Drive. O Drive tem `_backup-git` e `_backup-producao-edicao-videos`, que não estão no GitHub. `README.md`, `corrent.md`, `HISTORICO.md`, `CHANGELOG.md` e o guia 07 têm os mesmos tamanhos nas duas fontes.
- **Situação do projeto:** o README do repositório ainda indica a Etapa 10 como "em encerramento, até a aprovação final de Bruno". Bruno considera o projeto concluído.

A comparação foi por listagem e tamanho de arquivo, sem hash e sem percorrer todas as subpastas.

## Estado no portfólio atual (legado)

O código da `main` **não usa** a identidade oficial: favicon de estrela, paleta e fontes do "Codex do Mago". A marca aparece em texto como `ogarotodev`, sem sublinhado, em `Navbar`, `Footer`, `Hero` e `index.html`. A adequação depende da fase de arquitetura e de aprovação.

## Em aberto (decisão de Bruno)

- Quais assets e tokens entram no portfólio, e como (cópia verificada, pacote, submódulo ou outro).
- Se a biblioteca React será usada, no todo ou em parte. Não se pressupõe incorporação integral.
- Se a abertura (`OwlIntro`) será usada no portfólio.
