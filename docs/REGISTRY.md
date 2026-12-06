# Registo de Alterações e Log de Decisões (Changelog / ADR)

## 📝 Histórico de Decisões Arquiteturais (ADRs)
- **ADR-001: [Título Curto]**
  - **Contexto:** Por que esta decisão foi necessária?
  - **Decisão:** O que foi escolhido (ex: banco NoSQL em vez de Relacional).
  - **Consequências:** Impacto positivo e negativo no desenvolvimento futuro.

## 🪵 Diário de Bordo da IA (Agent Log)
*Utilizado para a IA registar o que fez ao final de sessões longas para que a próxima IA entenda o estado atual.*
- **[DATA]:** [Descrição sucinta da última alteração estrutural ou bug complexo resolvido].
- **2026-12-06:** Analisado o pedido inicial do SCC (email e procedimentos 01–03). As conclusões estão em [`INVESTIGATION.md`](./INVESTIGATION.md). O rascunho da resposta à cliente está em [`resposta_email_01.MD`](../resposta_email_01.MD). Ainda não há código. Estamos à espera do ficheiro Access e de saber como funciona o catálogo da BNP.
- **2026-12-06 (2):**
  - Descarregados os anexos que faltavam: `2026.accdb` e a Proposta Técnica. Estão em `dados/`, que o Git ignora, porque contêm dados reais.
  - O antigo `.ignore` passou a `.gitignore` (o Git não lia o anterior).
  - A base Access foi analisada com mdbtools: tabelas, preenchimento dos campos e vocabulários.
  - A Proposta Técnica alarga o âmbito para cinco módulos.
  - O INVESTIGATION.md foi atualizado e o rascunho da resposta reescrito. A primeira versão pedia anexos que já tinham sido enviados.
  - Para ler a base: `LC_ALL=en_US.UTF-8 mdb-export dados/2026.accdb "<tabela>"`. O locale é necessário para tabelas com acentos.
