# Currículo Base — Viccenzo Gottardo Boff

> **Papel deste arquivo (importante):** este `.md` é o **espelho legível e a spec de
> entrada** do currículo. A fonte de verdade técnica que alimenta a tela e o PDF é
> `src/data/cv.ts` (objeto `cvData`, tipado por `src/types/cv.types.ts`) — mas **este
> arquivo deve refletir 100% do conteúdo daquele**, campo a campo.
>
> **Fluxo de trabalho:** quando o currículo real mudar (curso concluído, novo emprego,
> novo projeto, novo idioma, nova skill, nova métrica…), **o Viccenzo edita primeiro
> aqui**, em linguagem natural, como uma spec. O Claude então propaga a mudança para
> `src/data/cv.ts` seguindo os padrões do projeto (tipos em `src/types/cv.types.ts`,
> design system por tokens, regeneração do PDF via `pnpm generate:cv-pdf` se `cvData`
> mudou, testes) e mantém os dois em sincronia. Detalhes do fluxo: `CLAUDE.md` §3.
>
> A ordem das seções abaixo espelha a ordem dos campos de `cvData`, para facilitar a
> sincronização campo a campo. Os nomes entre parênteses (ex.: `targetRole`) apontam o
> campo correspondente no `cv.ts` — pode ignorá-los ao digitar; servem para a sincronização.

---

## 1. Contato (`contact`)

- **Nome (`name`):** Viccenzo Gottardo Boff
- **Cargo alvo (`targetRole`):** Analista de Automação de Processos e Desenvolvedor Full Stack
- **Telefone (`phone`):** 49 99142-9722
- **E-mail (`email`):** <viccenzoboff@gmail.com>
- **Assunto automático do e-mail (`emailSubject`):** Oportunidade Profissional – Contato via Currículo Online
- **Mensagem padrão do WhatsApp (`whatsappMessage`):** Olá Viccenzo! Vi seu currículo online e gostaria de conversar.
- **Localização (`location`):** Chapecó - SC
- **GitHub (`github`):** <https://github.com/viccenzo-boff>

---

## 2. Resumo Profissional (`summary`)

Analista de Automação e acadêmico de Sistemas de Informação na Unoesc, com experiência em desenvolvimento full-stack, RPA e integração com ERP. Em três meses no Grupo Bugio, entregou sete sistemas em uso por áreas como PCP, faturamento, RH e TI. Traz base sólida em Suporte Técnico avançado, Garantia de Qualidade (QA) e análise de regras de negócio em ERPs, que aplica do levantamento com o usuário à operação em ambientes Windows e Ubuntu. Destaca-se pela comunicação assertiva, liderança em treinamentos e foco na experiência do usuário.

---

## 3. Métricas de Impacto (`impactMetrics`)

- **≈ 50 h — Horas Poupadas por Mês (estimativa):** Soma conservadora de sete sistemas em uso no Grupo Bugio: volume mensal × minutos poupados. Estimativa, ainda não medida.
- **7 — Sistemas em Uso em 3 Meses:** Portais e robôs entregues no Grupo Bugio para áreas como PCP, faturamento, RH e TI.
- **+1000 — Testes Automatizados:** Casos de teste do portal de PCP, o sistema mais crítico da entrega.
- **+600 — Atendimentos de Alta Complexidade:** Suporte técnico conduzido em 8 meses, com satisfação média de 4,95/5,0.
- **+150 — Melhorias e Falhas Reportadas:** Cartões de bug hunting documentados tecnicamente junto à equipe de desenvolvimento.
- **< 5% — Taxa de Retrabalho em QA:** Reopen/retorno sobre mais de 130 cartões homologados em produção.

---

## 4. Experiências Profissionais (`experiences`)

### 4.1 Analista de Automação Júnior — Grupo Bugio (Ecofrigo)

**Período:** 10/2026 - Atuante | **Localização:** Chapecó, SC

- **Portais e Automações em Uso:** Desenvolvimento, em três meses, de sete sistemas utilizados por áreas como PCP, faturamento, RH e TI, do levantamento com o usuário ao deploy em servidor próprio, com ganho estimado em cerca de 50 horas por mês (estimativa conservadora: volume mensal × minutos poupados).
- **Integração com ERP:** Leitura e gravação no SQL Server do ERP Cigam, com escrita restrita às tabelas autorizadas e separação, por código e por teste, entre os ambientes de homologação e produção.
- **Digitalização de Solicitações:** Portal de cadastro de empresas que preenche o formulário a partir do CNPJ, com segunda fonte de consulta em caso de falha, e portal de manutenção do valor de frete por quilo das 27 UFs com histórico de cada alteração, antes feita à mão no banco de dados.
- **RPA e Visão Computacional:** Robô semanal que baixa e prepara as atualizações do sistema de RH (cerca de 5 GB por versão) e robô que, de hora em hora, identifica cadastros faciais recusados por duplicidade, compara as fotos e avisa o RH.
- **Governança de Código:** Criação da organização da empresa no GitHub e centralização de sistemas dispersos em pastas de máquinas virtuais; refatoração de um RPA herdado, com configuração fora do código, tratamento de janelas inesperadas e deploy reversível.
- **Desenvolvimento Assistido por IA:** Uso do Claude Code com especificação, testes automatizados e registro das decisões de arquitetura; em fase de análise ou testes, um servidor MCP que lê e-mails e grava rascunhos para revisão humana, a conferência semanal de títulos a receber e a conferência de documentos de carga.

### 4.2 Analista de Suporte Técnico / QA — Dotse

**Período:** 10/2025 - 09/2026 | **Localização:** Chapecó, SC

- **Atendimento Técnico e Experiência do Usuário:** Condução de mais de 600 atendimentos de suporte de alta complexidade em um período de 8 meses, mantendo uma consistência rigorosa de qualidade com média de satisfação de 4,95/5,0.
- **Triagem e Diagnóstico de Falhas (Bug Hunting):** Atuação proativa na identificação de vulnerabilidades e oportunidades de evolução do sistema, resultando na abertura e documentação técnica de aproximadamente 150 cartões de melhorias e reportes de falha junto à equipe de desenvolvimento.
- **Garantia de Qualidade (Quality Assurance):** Responsável pela homologação e execução de testes de software em mais de 130 cartões mapeados, assegurando a estabilidade das entregas no ambiente de produção com uma taxa de retrabalho (reopen/retorno) inferior a 5%.

### 4.3 Suporte Técnico Fiscal/Contábil — IXC Soft

**Período:** 10/2024 - 09/2025 | **Localização:** Chapecó, SC

- Atuação consultiva na análise e resolução de problemas complexos em sistemas ERP, com foco em módulos fiscais e contábeis.
- Análise de regras de negócio para obrigações acessórias como SPED Fiscal, SPED Contribuições e Sintegra.
- Especialização em processos de emissão de notas fiscais de diversos modelos (NF-e 55, NFC-e 65, NFCom 62, NFSC 21/22).
- Elaboração de documentação técnica para melhorias no sistema e report de bugs para a equipe de gestão de produtos, participando indiretamente do ciclo de vida do software.
- Condução de treinamentos internos sobre proatividade, comunicação e oratória para 10 colaboradores, contribuindo para o desenvolvimento da equipe.
- Mentoria de 5 novos colaboradores, acelerando sua integração e compreensão dos conceitos do sistema e processos fiscais.

### 4.4 Vendedor Líder — Dona Loca

**Período:** 02/2023 - 10/2024 | **Localização:** Chapecó, SC

- Responsável pelo treinamento completo de 5 novos colaboradores, abordando desde o atendimento ao cliente até os processos operacionais da loja.
- Gestão de operações diárias, incluindo controle de caixa, organização de estoque, entrada de mercadoria e emissão de notas fiscais.
- Desenvolvimento de uma abordagem de venda consultiva, resultando no aumento de aproximadamente 10% no ticket médio e na fidelização de clientes.

---

## 5. Projetos (`projects`)

> A ordem abaixo espelha a ordem do array `projects` em `cv.ts` — que é a ordem
> em que os cards aparecem na tela e no PDF.

### 5.1 Portal de Planejamento e Controle de Produção (PCP)

- **Descrição:** Sistema web do frigorífico Ecofrigo (Grupo Bugio) que reúne o plano diário de produção de duas unidades, antes controlado em planilhas isoladas, e acompanha o produzido de cada item a partir do ERP.
- **Stack:** Next.js 16, React 19, TypeScript, Prisma 7, PostgreSQL, SQL Server
- **Repositório (`repoUrl`):** ausente — código privado da empresa; o card e o PDF dizem isso no lugar do link.

**Destaques (`highlights`):**

- Sincronização periódica com o ERP, que compara o produzido com a meta de cada item e atualiza as telas em tempo real, com modo TV para o chão de fábrica e cards para celular.
- Envio do plano ao ERP para que ele bloqueie a produção do item ao atingir a meta, com a escrita restrita às tabelas autorizadas por uma guarda no código.
- Importação da planilha oficial com validação linha a linha, saldo levado de um turno para o outro, auditoria das alterações e relatório de planejado × produzido.
- Mais de mil casos de teste automatizados e publicação por botão, com volta automática à versão anterior em caso de falha.
- Ganho estimado em cerca de 22 horas por mês (estimativa conservadora: planos por mês × minutos poupados por plano).

**Palavras-chave de busca (`searchKeywords`):** PCP, ERP, Cigam, produção, frigorífico, chão de fábrica, Ecofrigo, Grupo Bugio.

### 5.2 Portal de Autoatendimento de TI

- **Descrição:** Portal web em que o operador do chão de fábrica da Ecofrigo (Grupo Bugio) abre um chamado no GLPI em três toques, sem login, e uma segunda versão em que o técnico registra os pedidos recebidos por rádio, e-mail, WhatsApp ou pessoalmente.
- **Stack:** React 19, TypeScript, Nginx, n8n, GLPI, whisper.cpp
- **Repositório (`repoUrl`):** ausente — código privado da empresa; o card e o PDF dizem isso no lugar do link.

**Destaques (`highlights`):**

- Formulário reduzido ao essencial: a matrícula é conferida no cadastro do RH e o sistema preenche requerente, localização e origem do chamado.
- Relato por áudio ou foto, com transcrição automática em português por um modelo de fala executado em servidor próprio, sem envio do áudio para a internet.
- Credenciais da API mantidas só no servidor, que repassa ao GLPI apenas as operações usadas pelo portal.
- Ganho estimado em cerca de 7 horas por mês (estimativa conservadora: chamados por mês × minutos poupados por chamado).

**Palavras-chave de busca (`searchKeywords`):** autoatendimento, chamado, service desk, help desk, transcrição, Ecofrigo, Grupo Bugio.

### 5.3 Portal de Conciliação Cambial

- **Descrição:** Portal do faturamento da Ecofrigo (Grupo Bugio) que concilia as ordens de pagamento recebidas do exterior com as notas fiscais de exportação e gera a planilha de conversão cambial, antes montada à mão.
- **Stack:** React 19, TypeScript, Express 5, PostgreSQL, SQL Server, Docker
- **Repositório (`repoUrl`):** ausente — código privado da empresa; o card e o PDF dizem isso no lugar do link.

**Destaques (`highlights`):**

- Leitura automática do extrato em PDF do banco, com conferência da soma das ordens contra o saldo informado no documento.
- Sugestão das notas que fecham cada ordem por busca exata de combinações de até oito notas (meet-in-the-middle), com consulta somente leitura ao ERP das duas unidades.
- Cotação oficial (PTAX) obtida da API do Banco Central e cálculo validado por um teste que reproduz ao centavo uma planilha feita à mão.
- Ganho estimado em cerca de 10 horas por mês (estimativa conservadora: extratos por mês × minutos poupados por extrato).

**Palavras-chave de busca (`searchKeywords`):** conciliação, câmbio, exportação, PTAX, financeiro, Ecofrigo, Grupo Bugio.

### 5.4 Plataforma de CI/CD e Template de Automações

- **Descrição:** Base comum das automações do Grupo Bugio: workflows reutilizáveis do GitHub Actions e um template de aplicação com design system, padrões de integração e modelos de documentação.
- **Stack:** GitHub Actions, Docker, Bash, PowerShell, React 19, Tailwind CSS 4
- **Repositório (`repoUrl`):** ausente — código privado da empresa; o card e o PDF dizem isso no lugar do link.

**Destaques (`highlights`):**

- Workflows centrais de testes, busca de segredos e auditoria de dependências para projetos Node e Python, adotados por nove repositórios.
- Publicação e reversão por botão em servidores Linux e Windows da rede interna, no lugar da cópia manual de arquivos para as máquinas virtuais.
- Template com componentes de interface, regras de acessibilidade e registros de decisão de arquitetura (ADRs), do qual partem os portais novos.
- Sincronização dos commits com os projetos do GLPI por um hook do Git, sem digitação manual do andamento.

**Palavras-chave de busca (`searchKeywords`):** CI/CD, DevOps, deploy, rollback, template, design system, Grupo Bugio.

### 5.5 Sistema de Empréstimo de Equipamentos

- **Descrição:** Sistema full-stack para o controle de empréstimo de notebooks, tablets e extensões dos cursos de computação da Unoesc, projetado para rodar na rede local da secretaria: um portal de toque em que o estudante retira e devolve na bancada e um painel administrativo para a conferência física, o inventário e os cadastros.
- **Stack:** Next.js 16, TypeScript, Prisma 7, SQLite, BPMN 2.0, MkDocs
- **Repositório (`repoUrl`):** <https://github.com/viccenzo-boff/sistema-emprestimo-equipamentos>
- **Wiki (`docsUrl`):** <https://viccenzo-boff.github.io/sistema-emprestimo-equipamentos/> — renderizada como 2º botão do card ("Ver a wiki") e como linha "Documentação" no PDF. É a **raiz** de propósito: o `mike` redireciona a raiz para a versão padrão, então o link não quebra quando sair a `v1.1`.

**Destaques (`highlights`):**

- Modelagem de cinco processos de negócio em BPMN 2.0, com o diagrama publicado derivado do arquivo-fonte por um exportador próprio, que confere em modo verificação se o SVG no disco corresponde à fonte.
- Análise de regra de negócio a partir da operação real: a devolução declarada pelo estudante no tablet é separada da baixa física conferida pela secretaria, de modo que o equipamento só volta ao estoque depois de recolhido no balcão — o que torna mensurável o tempo em que ele fica parado na bancada.
- Wiki operacional bilíngue (português e inglês) de 31 páginas, publicada automaticamente por GitHub Actions com três portões de qualidade — build estrito, vocabulário controlado e verificação de links e âncoras — que bloqueiam o deploy da documentação.
- Verificação de cada entrega contra o sistema em execução, por navegador real e por chamadas HTTP às Server Actions, com migrations ensaiadas em cópia do banco antes de tocar o arquivo real para preservar o histórico de empréstimos.

**Palavras-chave de busca (`searchKeywords`):** BPMN, processo, documentação, wiki, MkDocs, regra de negócio, inventário, empréstimo, Unoesc, QA, migration, Server Actions, SQLite, Prisma.

### 5.6 Birthday.ai

- **Descrição:** Sistema full-stack de mensageria que automatiza felicitações de aniversário em grupos: orquestra o Gemini 2.5 Flash para gerar mensagens personalizadas com IA e as envia via WhatsApp.
- **Stack:** TypeScript, Node.js, Next.js, Gemini 2.5 Flash, WhatsApp, Vercel
- **Repositório (`repoUrl`):** <https://github.com/viccenzo-boff/birthday.ai>
- **Demo (`liveUrl`):** <https://birthday-ai-three.vercel.app> — guardada nos dados, mas **não renderizada** no site (a demo exige login; só o repositório é exibido — `prd.md` §6).

**Destaques (`highlights`):**

- Orquestração do Gemini 2.5 Flash para geração automática de mensagens de aniversário personalizadas por destinatário.
- Integração com WhatsApp via biblioteca não oficial — decisão deliberada de arquitetura, avaliada frente à API oficial do Meta, para operar com custo zero.
- Aplicação full-stack em TypeScript (backend + frontend Next.js) com painel administrativo, publicada na Vercel.
- Processo de desenvolvimento disciplinado com Spec-Driven Development (SDD) e ciclo Plan–Execute–Review–Test (PERT), da especificação à homologação.

**Palavras-chave de busca (`searchKeywords`):** IA, mensageria, SDD, Spec-Driven Development, PERT. — moradas no item desde a entrega do 2º projeto; antes viviam na constante do laço do índice e teriam passado a indexar **qualquer** projeto novo por elas.

---

## 6. Educação (`education`)

- **Graduação (`degree`):** Sistemas de Informação
- **Instituição (`institution`):** Unoesc
- **Status (`status`):** Cursando 6º Período
- **Previsão de conclusão (`completionYear`):** 2027

---

## 7. Idiomas (`languages`)

- **Inglês:** Avançado
- **Português:** Nativo

Níveis válidos no tipo `LanguageLevel`: Básico | Intermediário | Avançado | Fluente | Nativo.

---

## 8. Monitorias Acadêmicas (`monitorias`)

- **Monitor de Gerência de Projetos** — 2026/1
- **Monitor de Interconectividade de Computadores** — 2025/2
- **Monitor de Engenharia de Software** — 2025/1
- **Monitor de Estrutura de Dados** — 2024/2
- **Monitor de Algoritmos e Lógica da Programação** — 2024/1

---

## 9. Stack Tecnológica / Ferramentas (`technologies`)

Ferramental hands-on concreto (bloco otimizado para ATS — só hard-tech; `prd.md` §6).

- **Linguagens e Frameworks:** TypeScript, Python, Java, HTML, CSS, Node.js, React, Next.js, Express
- **Bancos de Dados:** SQL Avançado (gatilhos e procedures), PostgreSQL, SQL Server, MariaDB, Modelagem relacional, Controle de concorrência
- **Infra, Deploy e Ferramentas:** Docker, GitHub Actions, Nginx, Linux (Ubuntu Server), Vercel, Supabase, pgAdmin, DBeaver, Git
- **Automação e IA:** RPA com Playwright e PyAutoGUI, n8n, Integração com ERP (Cigam), OpenCV, whisper.cpp, Servidor MCP, Orquestração de LLM (Gemini 2.5 Flash), Claude Code

---

## 10. Competências e Metodologias (`technicalSkills`)

Competências conceituais de engenharia, governança e gestão.

- **Governança e Gestão de TI:** COBIT, ITIL, Alinhamento estratégico de infraestrutura de TIC, Operação de processos de Service Desk
- **Gerência de Projetos:** Elaboração de escopo (TAP/EAP), Cronogramas com caminho crítico (Gantt, PERT), Abordagens tradicionais, Abordagens ágeis (Scrum), Abordagens híbridas
- **Sistemas Distribuídos e IoT:** Arquiteturas distribuídas, Modelagem de redes para Internet das Coisas, Protocolos MQTT/CoAP, Modelos Cloud/Edge Computing
- **Desenvolvimento de Software e DevOps:** Desenvolvimento web/mobile em multicamadas (MVC), Consumo de APIs RESTful estruturadas, Práticas de escrita de código limpo (Clean Code), CI/CD com publicação reversível, Spec-Driven Development, Registro de decisões de arquitetura (ADR)
- **Conhecimentos Fiscais e de Negócio:** Análise de regras de negócio em sistemas ERP, Rotinas de obrigações acessórias (SPED, Sintegra), Múltiplos modelos de emissão de notas fiscais eletrônicas

---

## 11. Competências Comportamentais (`softSkills`)

### 11.1 Comunicação Estratégica e Oratória

Habilidade consolidada em traduzir conceitos puramente técnicos para públicos diversos, mediar a interlocução direta entre as partes interessadas do negócio e conduzir apresentações para grandes grupos com desenvoltura.

- **Evidência (`evidence`):** Palestra/workshop sobre o universo de Duna para ~40 pessoas na Unoesc (2026/1), além de treinamentos corporativos de comunicação e oratória para 10 colaboradores.

### 11.2 Trabalho em Equipe e Liderança

Experiência prática na liderança colaborativa de projetos de software em laboratório, mentoria de equipes e condução de treinamentos corporativos.

### 11.3 Resolução de Problemas Complexos

Perfil analítico focado no diagnóstico preciso de falhas de sistemas e melhoria contínua de infraestrutura por meio de metodologias de resolução de problemas reais.

### 11.4 Adaptabilidade e Orientação ao Valor

Alta resiliência psicológica para atuar sob a pressão de incidentes críticos e velocidade de autoestudo para assimilar imediatamente novas tecnologias emergentes.

---

## 12. Certificações e Cursos (`certifications`)

Bloco **"Certificações e Cursos"** da macro-seção "Formação e Desenvolvimento", agora
alimentado pelo campo `certifications` de `cvData` (tipo `Certification`) — renderizado na
tela e no PDF.

**Fluxo para novos cursos:** o usuário descreve o curso abaixo (nome, instituição, período,
carga horária, credencial e os domínios que dominou); ao receber o **OK**, o Claude
adiciona o item em `cv.ts`, no índice de busca e na seção do PDF, regenera o PDF e roda os
testes. Um campo novo no tipo `Certification` só é criado quando o formato do curso exigir.

### 12.1 Contabilidade Básica

- **Instituição:** UCEFF
- **Patrocínio:** custeado pela IXC Soft (empresa onde atuava), cursado em horário de trabalho — um encontro por semana ao longo de um semestre.
- **Período:** 2025/2
- **Carga horária:** 80 horas
- **Credencial:** conclusão com diploma e certificação.
- **Relevância:** aprofunda a competência "Conhecimentos Fiscais e de Negócio" — dá base contábil formal à análise de regras de negócio fiscais/contábeis em ERPs (leitura de Balanço Patrimonial e DRE, domínio do regime de competência), diferencial para atuar na fronteira entre TI e o financeiro.

**Domínios adquiridos (`highlights`):**

- **Fundamentos e equação patrimonial** — Ativo, Passivo e Patrimônio Líquido; a igualdade Ativo = Passivo + PL e a leitura das situações líquidas (incluindo passivo a descoberto), sob o Princípio da Entidade.
- **Método das partidas dobradas** — lógica de débito e crédito, escrituração no Livro Diário e no Razão (razonetes) e fechamento do Balancete de Verificação.
- **Regimes e apuração de resultado** — regime de competência vs. caixa, classificação de fatos contábeis (permutativos, modificativos e mistos) e encerramento do exercício (ARE).
- **Demonstrações contábeis** — estruturação do Balanço Patrimonial (Circulante / Não Circulante) e da DRE, e cálculo do CMV (Estoque Inicial + Compras − Estoque Final).
