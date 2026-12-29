# Tarefas — 002 · Experiência no Grupo Bugio e projetos de automação

**Spec:** [spec.md](spec.md) · **Plano:** [plan.md](plan.md)
**Status: ✅ concluída — 9/9 tarefas · 2026-12-29**

> `[x]` feito · `[ ]` a fazer · `[P]` paralelizável (não depende da anterior)

---

## Fase 1 — Reconciliação (antes da primeira edição)

- [x] T001 Ler constituição, dados, tipos e consumidores de `cvData.projects` — *sem commit: leitura*
- [x] T002 Levar ao usuário datas, autoria, uso real e formato, numa rodada só — *8 perguntas, todas respondidas*
- [x] T003 [P] Conferir no código dos projetos cada afirmação do texto — *3 reprovadas, ver plan.md §3*

## Fase 2 — Currículo

- [x] T004 Tornar `repoUrl` opcional no tipo, no card e no PDF — `848b12e`
- [x] T005 Experiência, projetos, métricas, resumo, cargo-alvo e stack em `cv.ts` — `848b12e`
- [x] T006 Espelhar em `cv_base.md` — `848b12e`
- [x] T007 Regenerar PDF, manifesto e capturas do README — `848b12e`

## Fase 3 — Documentação

- [x] T008 Atualizar constituição, arquitetura e decisões — *commit de documentação desta entrega*
- [x] T009 Fechar spec, plano, tarefas e índice — *commit de documentação desta entrega*

---

## Verificação (Definição de Pronto — constituição, Artigo IV)

| Portão | Resultado |
| --- | --- |
| `pnpm lint` | zero warnings |
| `pnpm test:unit` | 21/21 |
| `pnpm build` | verde, "hash confere" |
| `pnpm test:e2e` | 30/30 |
| B1 e B2 | conferidos por captura em 1280px, tema escuro |
| B3 | sem rolagem horizontal em 1280px (claro e escuro) e 375px (claro) |
| B4 | todas as menções a horas em `cv.ts` marcadas como estimativa |
| Contraste do texto novo | 4,83:1 (claro) · 7,76:1 (escuro) — mínimo 4,5 |
| Lighthouse acessibilidade | 96 nos dois temas, igual ao site publicado; as 5 falhas são os números das monitorias, anteriores à entrega |

## Descoberto durante a execução

- Números das monitorias com contraste de 1,83:1 (claro) e 2,17:1 (escuro) —
  [backlog](../README.md#dívida-técnica-descoberta).
