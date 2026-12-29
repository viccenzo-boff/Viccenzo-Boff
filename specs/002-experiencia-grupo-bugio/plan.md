# Plano — 002 · Experiência no Grupo Bugio e projetos de automação

> **O como.** Congela quando a entrega fecha: é o registro datado de como *esta*
> entrega foi planejada e do que a execução ensinou.

**Spec:** [spec.md](spec.md) · **Tarefas:** [tasks.md](tasks.md) · **Status:** concluída

---

## 1. Abordagem escolhida

Conferir cada afirmação no código dos projetos, escrever `cv.ts` e `cv_base.md` a
partir do mesmo texto e só então regenerar o PDF. Dois commits: o currículo (com
a mudança de tipo, que só existe por causa dele) e a documentação da entrega.

## 2. Alternativas descartadas

| Alternativa | Por que não |
| --- | --- |
| Campo novo (`isPrivate`) no tipo `Project` | A ausência de `repoUrl` já diz a mesma coisa; dois campos poderiam se contradizer |
| Trocar as três métricas da Dotse pelas novas | Apagaria resultado medido em favor de um estimado; as seis convivem em duas fileiras |
| Quinta categoria "Automação" na stack | Deixaria um card sozinho na grade de duas colunas; entrou em "Automação e IA" |

## 3. Armadilhas encontradas na execução

- **"Deploy com sucesso" inclui simulação.** O GitHub Actions marca como sucesso a
  execução do botão com a opção *simular*. Só o log diferencia.
- **Documento defasado contra o código.** A spec do portal de conciliação diz que
  o PDF divergente é recusado; uma spec posterior mudou para aviso. O texto do
  currículo fala em "conferência", que vale para o estado atual.
- **"Escrita em uma única tabela" era falso.** O portal de PCP tem mais de uma
  exceção de escrita. O texto diz "tabelas autorizadas".

## 4. Fora de escopo (e por quê)

- Contraste dos números decorativos das monitorias, que derruba o Lighthouse para
  96: já existe no site publicado e não é desta entrega. Foi para o backlog.
