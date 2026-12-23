# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Portfólio pessoal (SPA) de Bruno Santos, com a identidade visual **"Codex do Mago"**. Documentação, interface e commits em pt-BR.

O `AGENTS.md` é a especificação completa do projeto: design tokens, regras eMAG 3.1 / WCAG 2.0 AA, especificação de cada seção, guardrails e checklist final. Leia-o antes de mexer em UI. Onde ele diverge do código, vale o código:
- O stack real (`package.json`) é **React 19, React Router 7, Vite 8 e TypeScript 6**, e não React 18 / Router v6.
- Existe uma seção `Experience` (com `ExperienceCard` e `src/data/experience.ts`) que o AGENTS.md não descreve.
- O `vite.config.ts` não tem `manualChunks`, porque o Rolldown do Vite 8 divide os chunks sozinho.
- Não há GitHub Actions: o Vercel faz o deploy direto a cada push na `main`.

## Comandos

```bash
npm run dev                 # Vite em http://localhost:5173
npm run build               # tsc -b && vite build (o typecheck faz parte do build)
npx tsc -b                  # só o typecheck
npm run lint                # ESLint 9, flat config em eslint.config.js
npm test                    # vitest run (jsdom)
npx vitest run src/components/ui/SkillBar.test.tsx   # um arquivo
npx vitest run -t "nome do teste"                    # testes cujo nome casa com o padrão
```

- Instalar com `npm install --legacy-peer-deps` (ou `npm ci --legacy-peer-deps`), como faz o Vercel (`vercel.json`). Há conflito de peer deps no ESLint.
- O `.eslintrc.cjs` é legado e o ESLint 9 o ignora. A config ativa é `eslint.config.js`, que **não** inclui `jsx-a11y`.
- Em 22/12/2026, `npm run lint` já tinha 12 erros (entre eles `no-explicit-any` em `src/setupTests.ts`). Typecheck e testes (5) passavam.

## Arquitetura

- **Rotas** (`src/App.tsx`): `/` (`HomePage`, que reúne as seções), `/acessibilidade` e um 404 inline. `SkipLinks` (primeiro no DOM), `ScrollProgress`, `AccessibilityBar`, `MagicCursor`, `Navbar` e `Toaster` ficam fora de `<Routes>` e aparecem em todas as páginas. O `Hero` é import estático (LCP); as demais seções são `lazy()` dentro de `<LazyMotion features={domAnimation}>`. Use `m.*` do Framer Motion, não `motion.*`.
- **Three.js:** o `ParticleCanvas` é carregado com `lazy()` dentro do `Hero`. Com `prefers-reduced-motion`, ele é trocado por um gradiente estático; o canvas tem sempre `aria-hidden` e `pointer-events: none`. O `MagicCursor` não renderiza em toque (`pointer: coarse`) nem com reduced motion. Os dois usam `src/hooks/useReducedMotion.ts`.
- **Conteúdo separado da apresentação:** textos de projetos, skills, publicações, formação e experiência ficam em `src/data/*.ts`, tipados por `src/types/index.ts`. Para mudar conteúdo, edite os dados, não os componentes.
- **Tokens de cor:** `src/styles/globals.css` é a fonte da verdade. `:root` é o tema escuro (padrão), `[data-theme="light"]` o claro e `[data-high-contrast="true"]` o alto contraste. O `tailwind.config.ts` mapeia as variáveis (`gold`, `purple-magic`, `emerald-magic` etc.), e os componentes também as usam direto (`text-[var(--color-...)]`). Para **texto**, use as variantes `--color-*-text` (`gold-text`, `purple-text`, `purple-dim-text`, `emerald-text`), que são as ajustadas para contraste ≥ 4.5:1 em cada tema. Ao alterar uma cor, confira o contraste nos dois temas.
- **Tema:** `src/hooks/useTheme.ts` grava os atributos `data-*` no `<html>` e persiste no `localStorage` com as chaves `codex-theme` e `codex-high-contrast`. Se renomear essas chaves, quem já visitou perde a preferência salva.
- **Formulário de contato** (`src/components/sections/Contact.tsx`): EmailJS direto do cliente, sem backend. As variáveis `VITE_EMAILJS_*` (ver `.env.example`) são **públicas** no bundle.
- **Testes:** `src/setupTests.ts` cria mocks de `matchMedia` (sempre `matches: false`), `IntersectionObserver` e `ResizeObserver`. Para testar reduced motion, sobrescreva `matchMedia` no próprio teste. Alias `@/` → `src/` (configurado em `vite.config.ts` e no tsconfig).

## Deploy

Vercel, com deploy automático a cada push na `main`. O `vercel.json` define install com `--legacy-peer-deps`, rewrite de SPA para `index.html`, headers de segurança e cache imutável em `/assets`.
