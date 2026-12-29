# Spec — 002 · Experiência no Grupo Bugio e projetos de automação

> **O quê e por quê.** Congela quando aprovado: a partir daí, mudança de rumo é
> uma spec nova ou uma nota datada no fim, nunca reescrita silenciosa.
> O **como** vive no [plan.md](plan.md); o **em que pé está**, no
> [tasks.md](tasks.md).

**Data:** 2026-12-29 · **Status:** concluída

---

## 1. Objetivo

Quem lê o currículo passa a ver a experiência atual no Grupo Bugio, com quatro
projetos em destaque e o ganho em horas identificado como estimativa.

## 2. Descobertas

Os repositórios da empresa são privados. A conferência foi feita neles, em
2026-12-29, e aqui fica só o que pode ser público.

| Fato | Valor | Como foi conferido |
| --- | --- | --- |
| Início no Grupo Bugio e fim na Dotse | 01/10/2026 e 09/2026 | informado pelo usuário |
| Sistemas próprios em uso pelas áreas | 7: PCP, autoatendimento de TI, conciliação cambial, cadastro de empresas, valor por quilo, RPA de atualizações do sistema de RH e RPA de face duplicada | informado pelo usuário; autoria pelo histórico do Git |
| Em uso, sem ganho somado | template e CI/CD, sincronização com o GLPI, RPA de inconsistências (herdado, só refatorado) | informado pelo usuário |
| Organização no GitHub | criada em 05/10/2026 | `gh api orgs/<org>` |
| Repositórios que chamam os workflows centrais | 9, fora o próprio | `git grep` em `origin/main` |
| Casos de teste do portal de PCP | 1.060 declarações `it`/`test` em 93 arquivos | `grep` nos arquivos versionados |
| Turnos de produção | 2 por unidade, 2 unidades | horários padrão no código do portal |

**Reprovado na conferência:** a contagem de deploys bem-sucedidos. Em 12
execuções amostradas, 2 eram simulação. O número não entrou no currículo.

## 3. Decisões

| # | Decisão | Alternativa descartada e por quê |
| --- | --- | --- |
| D1 | Quatro cards (PCP, autoatendimento, conciliação, CI/CD); o resto na experiência | Um card por projeto: dilui os melhores e expõe os inacabados |
| D2 | `repoUrl` opcional; sem ele, card e PDF dizem "Código privado da empresa" | Link para repositório privado: 404 para o recrutador |
| D3 | Horas com o **piso** da estimativa e a palavra "estimativa" ao lado | Valor provável ou teto: não resiste à pergunta "como mediu?" |
| D4 | Cargo-alvo "Analista de Automação de Processos e Desenvolvedor Full Stack" | Só "Analista de Automação": confunde com automação industrial (CLP); e a maior parte da entrega é web |
| D5 | Sistemas herdados citados como centralização e refatoração | Citar como projeto próprio: não são de autoria do usuário |
| D6 | Fora do texto: endereços, nomes de tabelas, valores, pessoas e clientes | Repositório e site são públicos |

### 3.1 Como as horas foram estimadas

`horas por mês = volume mensal × minutos poupados por ocorrência ÷ 60`

Volume e minutos são **premissas**, não medições. O currículo usa a coluna "piso".

| Processo | Volume mensal (piso / provável / teto) | Minutos poupados | Piso | Provável | Teto |
| --- | --- | --- | --- | --- | --- |
| Plano de produção (PCP) | 88 planos: 2 unidades × 2 turnos × 22 dias | 15 / 20 / 30 | 22,0 h | 29,3 h | 44,0 h |
| Chamados de TI | 150 / 200 / 300 | 3 / 4 / 5 | 7,5 h | 13,3 h | 25,0 h |
| Conciliação cambial | 10 / 11 / 12 extratos | 60 / 90 / 120 | 10,0 h | 16,5 h | 24,0 h |
| Cadastro de empresas | 44 / 55 / 66 (2 a 3 por dia útil) | 8 / 9 / 10 | 5,9 h | 8,3 h | 11,0 h |
| Atualização do sistema de RH | 4,33 (semanal) | 30 / 45 / 60 | 2,2 h | 3,2 h | 4,3 h |
| Face duplicada | 4 / 6 / 8 casos | 30 / 40 / 60 | 2,0 h | 4,0 h | 8,0 h |
| Valor de frete por quilo | 2 / 3 / 4 alterações | 15 / 20 / 30 | 0,5 h | 1,0 h | 2,0 h |
| **Total** | | | **50,1 h** | **75,6 h** | **118,3 h** |

**Origem de cada premissa:** turnos, frequência semanal e ritmo dos extratos vêm
dos projetos. O volume de chamados, de cadastros, de casos de face e de
alterações de frete é suposição. Os minutos são suposição, comparada com
referências públicas quando existem:

- chamado de TI: [8,6 min de atendimento em média](https://www.thinkhdi.com/library/supportworld/2019/metric-of-month-ticket-handle-time) (HDI/MetricNet); a premissa poupa de 3 a 5;
- conciliação bancária: [2,6 a 5 h por conta](https://finance.yahoo.com/economy/policy/articles/bank-reconciliation-cycle-time-really-080053798.html) (APQC); a premissa poupa de 1 a 2 h por extrato;
- digitação de documento: [cerca de 12,5 min por nota](https://imagetotable.ai/references/invoice-processing-time-benchmark) (fonte secundária que cita o IOFM); a premissa poupa de 8 a 10;
- PCP, sistema de RH, face duplicada e frete: sem referência pública encontrada.

**Limite conhecido:** o PCP responde por 44% do piso e não tem referência
externa. É a primeira premissa a trocar por medição.

## 4. Escopo

### 4.1 Arquivos a mudar

| # | Arquivo | Mudança | Por quê |
| --- | --- | --- | --- |
| 1 | `src/data/cv.ts`, `.specify/memory/cv_base.md` | experiência, projetos, métricas, resumo, cargo-alvo, stack | fonte de verdade e espelho |
| 2 | `src/types/cv.types.ts`, `projects.tsx`, `cv-print-document.tsx` | `repoUrl` opcional | D2 |
| 3 | `skills-and-tools.tsx`, `metrics-dashboard.tsx` | ícone da categoria renomeada e comentários | categorias e contagens novas |
| 4 | `public/curriculo-viccenzo-boff.pdf`, `scripts/cv-pdf.manifest.json` | regenerados | constituição, Artigo II.2 |
| 5 | `README.md`, `docs/screenshots/` | métricas e capturas | refletem a tela |
| 6 | `constitution.md`, `architecture.md`, `decisions.md` | cargo-alvo, estado presente, decisões permanentes | Artigo V.2 |

### 4.2 Não muda

Textos das experiências anteriores (só a data final da Dotse), projetos pessoais,
certificações, formação, monitorias, idiomas e competências comportamentais.

## 5. Critérios de aceite

### 5.1 Portões automatizados

Só os da Definição de Pronto (constituição, Artigo IV).

### 5.2 Comportamento

| # | Critério | Como conferir |
| --- | --- | --- |
| B1 | Card sem `repoUrl` mostra "Código privado da empresa" e nenhum link | captura da seção Projetos |
| B2 | Projetos pessoais mantêm os botões de antes | captura da seção Projetos |
| B3 | Sem rolagem horizontal em 375px e 1280px | `scrollWidth` igual a `innerWidth` |
| B4 | Toda menção a horas traz a palavra "estimativa" ou "estimado" | busca em `cv.ts` |

## 6. Fora de escopo

- Medir as horas de verdade: depende de acesso aos sistemas da empresa.
- Cards para os projetos em análise, desenvolvimento ou testes.
