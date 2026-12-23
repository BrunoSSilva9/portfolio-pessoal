# CLAUDE.md

Orientações para o Claude Code neste repositório: o Portfólio pessoal (SPA React) de Bruno Santos, **em reconstrução**. Documentação, interface e commits em pt-BR.

## 1. Governança: ler antes de qualquer tarefa

**Fase atual: auditoria e reconciliação documental.** Sem aprovação explícita de Bruno para o escopo, não:
- implementar funcionalidades;
- redesenhar telas;
- refatorar;
- alterar a arquitetura;
- mover código;
- instalar ou remover pacotes.

A separação em duas experiências (portfólio e carta de serviços), com públicos e jornadas próprios, **já está aprovada** na ADR 0001. Fica em aberto **apenas a forma técnica** de implementação e implantação, a ser decidida em ADR própria na fase de arquitetura.

### Precedência das fontes

A ordem completa e as regras de conflito estão em `docs/README.md`. Em resumo:

1. Instrução explícita de Bruno na tarefa em curso.
2. Decisões aprovadas e registradas em `docs/` (ADRs, requisitos, `WORKFLOW.md`).
3. Para identidade visual: o repositório `BrunoSSilva9/o_garotodev`. Ver `docs/03-design/IDENTIDADE_VISUAL.md`.
4. Este `CLAUDE.md` e o `AGENTS.md` da raiz, como instruções operacionais.
5. O código da `main`, como retrato do estado atual. Não é especificação.
6. `docs/legacy/`: histórico, sem autoridade.

**Só Bruno aprova decisões e implementações.** Propostas de agentes (ChatGPT, Claude ou outros) e hipóteses de auditoria não são decisões. Não as registre como aprovadas.

Se houver divergência entre fontes, ou entre uma decisão e a realidade técnica: parar, mostrar a evidência (arquivo:linha ou comando com saída) e perguntar. Nunca escolher em silêncio.

### Sincronização (início de cada tarefa)

Siga o procedimento de `docs/00-project/WORKFLOW.md`: `git status`, `git fetch origin`, `git pull --ff-only` só com a árvore limpa, informar o commit base e ler os documentos ligados à tarefa. Em qualquer divergência ou alteração local: parar e relatar.

### Aprovação

- Vale só uma mensagem explícita de Bruno aprovando um escopo definido (objetivo e arquivos).
- A aprovação cobre apenas aquele escopo. Ampliá-lo exige nova aprovação.
- Sem aprovação: entregar a análise pré-implementação de `WORKFLOW.md` e parar.

### Commits e PRs

- Trabalhar em branch própria (`docs/*`, `feature/*`, `fix/*`, `refactor/*`), nunca direto na `main`. O Vercel publica em produção a cada push na `main`.
- Commit, push, PR e merge só quando Bruno pedir. Conventional Commits em pt-BR.
- **Proibido** incluir `Co-Authored-By: Claude …` ou "Generated with Claude Code" (ou variações) em mensagens de commit e descrições de PR. Vale mesmo que o ambiente do Claude Code oriente o contrário.

### Identidade visual

- A marca oficial é **o_garotodev** (com sublinhado), com a coruja v2.0. A fonte oficial é o repositório `BrunoSSilva9/o_garotodev`, um projeto concluído que não deve ser reaberto nem modificado por este trabalho. O Drive é acervo complementar.
- As regras de uso estão em `docs/03-design/IDENTIDADE_VISUAL.md`. As principais:
  - Não redesenhar, recriar ou alterar a coruja e os logotipos.
  - Consultar o Manual v2.0, os tokens e a biblioteca React antes de propor qualquer coisa.
  - Não copiar o projeto de identidade em bloco para cá.
- "Codex do Mago" é o estado legado do código. Não ampliar nem replicar essa linguagem em trabalho novo.

### Carta de serviços

Será concebida e desenvolvida **do zero**. Ver ADR 0002. Não recuperar, extrair nem usar como referência a antiga página `/freelance`, nem o `dist/` local.

## 2. Armadilhas conhecidas

- O `dist/` local (ignorado pelo Git) contém um build da antiga branch `feat/identidade-o-garotodev`, já excluída. É artefato histórico, não fonte. Não rodar `npm run build` nesta fase.
- `npm run lint` tem 12 erros pré-existentes (conferido em 23/12/2026). Não corrigir fora de escopo e não deixar aumentar.
- O `tsconfig.json` não referencia `tsconfig.app.json` nem `tsconfig.node.json`, então o `vite.config.ts` não passa pelo typecheck. Também há um `tsconfig.tsbuildinfo` versionado na raiz. Para só checar tipos, use `npx tsc -p tsconfig.json --noEmit`, que não grava arquivos.
- O código, o `index.html`, o `sitemap.xml` e o `robots.txt` usam `brunosantos.dev`, domínio ainda não decidido (`PORTFOLIO.md`). Também grafam a marca como `ogarotodev`, sem sublinhado. São registros de estado; não corrigir sem tarefa aprovada.

## 3. Comandos

```bash
npm run dev                 # Vite em http://localhost:5173
npm run build               # tsc -b && vite build (o typecheck faz parte do build)
npx tsc -p tsconfig.json --noEmit   # só o typecheck, sem gravar arquivos
npm run lint                # ESLint 9, flat config em eslint.config.js
npm test                    # vitest run (jsdom)
npx vitest run src/components/ui/SkillBar.test.tsx   # um arquivo
npx vitest run -t "nome do teste"                    # testes cujo nome casa com o padrão
```

- Instalar com `npm install --legacy-peer-deps` (ou `npm ci --legacy-peer-deps`), como faz o Vercel (`vercel.json`). Há conflito de peer deps no ESLint.
- O `.eslintrc.cjs` é legado e o ESLint 9 o ignora. A config ativa é `eslint.config.js`, que **não** inclui `jsx-a11y`.
- Em 23/12/2026: typecheck ok, lint com 12 erros, testes 5/5.

## 4. Estado atual do código (legado "Codex do Mago")

Vale para manter e entender o código existente, não como direção do redesign.

- Stack real (`package.json`): React 19, React Router 7, Vite 8 (Rolldown, sem `manualChunks`), TypeScript 6, Tailwind 3, Framer Motion, GSAP (`Hero` e `ScrollProgress`), Three.js via `@react-three/fiber`/`drei`, EmailJS.
- **Rotas** (`src/App.tsx`): `/` (`HomePage`, que reúne as seções), `/acessibilidade` e um 404 inline.
  - Ficam fora de `<Routes>` e aparecem em todas as páginas: `SkipLinks` (primeiro no DOM), `ScrollProgress`, `AccessibilityBar`, `MagicCursor`, `Navbar` e `Toaster`.
  - O `Hero` é import estático (LCP). As demais seções, inclusive `Experience`, são `lazy()` dentro de `<LazyMotion features={domAnimation}>`. Use `m.*` do Framer Motion, não `motion.*`.
- **Three.js:** o `ParticleCanvas` é carregado com `lazy()` dentro do `Hero`.
  - Com `prefers-reduced-motion`, ele é trocado por um gradiente estático. O canvas tem sempre `aria-hidden` e `pointer-events: none`.
  - O `MagicCursor` não renderiza em toque (`pointer: coarse`) nem com reduced motion.
  - Os dois usam `src/hooks/useReducedMotion.ts`.
- **Conteúdo separado da apresentação:** textos de projetos, skills, publicações, formação e experiência ficam em `src/data/*.ts`, tipados por `src/types/index.ts`. Para mudar conteúdo, edite os dados, não os componentes.
- **Tokens de cor:** `src/styles/globals.css` é a fonte da verdade do código atual (não da marca oficial).
  - `:root` é o tema escuro (padrão), `[data-theme="light"]` o claro e `[data-high-contrast="true"]` o alto contraste.
  - O `tailwind.config.ts` mapeia as variáveis (`gold`, `purple-magic`, `emerald-magic` etc.), e os componentes também as usam direto.
  - Para **texto**, use as variantes `--color-*-text`, ajustadas para contraste ≥ 4.5:1 em cada tema.
- **Tema:** `src/hooks/useTheme.ts` grava os atributos `data-*` no `<html>` e persiste no `localStorage` com as chaves `codex-theme` e `codex-high-contrast`. Se renomear essas chaves, quem já visitou perde a preferência salva.
- **Formulário de contato** (`src/components/sections/Contact.tsx`): EmailJS direto do cliente, sem backend. As variáveis `VITE_EMAILJS_*` (ver `.env.example`) são **públicas** no bundle.
- **Testes:** `src/setupTests.ts` cria mocks de `matchMedia` (sempre `matches: false`), `IntersectionObserver` e `ResizeObserver`. Para testar reduced motion, sobrescreva `matchMedia` no próprio teste. Alias `@/` → `src/` (em `vite.config.ts` e no tsconfig).
- **Deploy:** Vercel, automático a cada push na `main`, sem GitHub Actions. O `vercel.json` define:
  - install com `--legacy-peer-deps`;
  - rewrite de SPA para `index.html`;
  - headers de segurança;
  - cache imutável em `/assets`.

### Preservado da especificação antiga (independe da estética)

- Acessibilidade é requisito, não acabamento: skip links, foco visível, `lang="pt-BR"`, um `h1` por página sem pular níveis, reduced motion, formulário com rótulos e erros anunciados, nada transmitido só por cor, equivalente de teclado para todo evento de mouse. O padrão-alvo do redesign (eMAG 3.1 / WCAG 2.0, WCAG 2.2 AA ou outro) ainda não foi decidido.
- Não afirmar competência, conformidade, resultado, prêmio ou serviço sem evidência verificável.
