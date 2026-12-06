# Investigação e Pesquisa (Deep Research / Contexto)

## 🔍 Contexto

- **Cliente:** Serviço de Conservação das Coleções (SCC), Biblioteca Nacional de Portugal (BNP).
- **Interlocutora:** Liliana Silva, Coordenadora do SCC.
- **Sistema atual:** base de dados Microsoft Access "Livro de Registos AAAA". É criada uma base nova por cada ano.
- **Áreas servidas:** AC (Área de Conservação) e AE / A.E.C. (Área de Encadernação, "Corrente").
- **Fontes:**
  - [`inicial_email.MD`](../inicial_email.MD): pedido inicial da Liliana.
  - `01_Procedimento_Registo de Entradas e saídas de Obras_SCC.pdf`: criação de registos, situação, saída e impressão da ficha.
  - `02_Procedimento_Recolha de dados_SCC.pdf`: relatórios Saídas, Tipo de Doc./Trat. e Totais.
  - `03_Procedimento_Preenchimento da Estatistica Mensal do SCC.pdf`: mapa estatístico mensal em Excel.

## 📊 O que a cliente pede

### Pedidos explícitos

1. **Preencher a ficha a partir da cota.** Ao introduzir a cota, o título e os outros campos de identificação vêm do catálogo da BNP. Hoje são copiados à mão do Catálogo Geral.
2. **Relatórios para qualquer intervalo de datas.** Hoje os relatórios contam sempre de 1 de janeiro até à data de emissão.

### Necessidades implícitas

3. **Uma base para todos os anos, com o histórico de cada obra.** "Todos os anos temos de fazer livros novos exatamente por isso". Como os relatórios só contam desde janeiro, cria-se uma base Access nova todos os anos. Para saber se uma obra já veio ao restauro, é preciso abrir os "livros" um a um. O pedido 2 resolve a causa deste problema.
4. **Acabar com o cálculo manual da estatística mensal.** O procedimento 03 obriga a subtrair à mão, num Excel, os totais acumulados de um mês aos do mês anterior. Com relatórios por intervalo de datas este passo desaparece. O mapa mensal pode ser gerado pelo sistema.
5. **Registar mais informação.** A cliente diz que o Access "não nos permite grandes recolhas de informação", mas não especifica o quê. Está por esclarecer.
6. **Uma ferramenta prática e intuitiva.** A utilizadora não é técnica.

## 🧠 Descobertas

### Fragilidades do processo atual (não referidas no email)

| Área | Situação atual | Problema |
|------|----------------|----------|
| Nº de registo | Escrito à mão, formato `AAAA/xxxx`, sequencial | É preciso ir ver o último número usado; há risco de duplicados ou saltos |
| Situação Atual | Texto livre, ex.: `A.C. \| 2026 – ARM1 / agu.exp`; cada mudança é acrescentada no início | O histórico fica codificado no texto. Na saída o texto é substituído por "DEVOLVIDO", o que apaga o histórico |
| Exposição / Projeto | Texto livre com prefixo `x.` (exposição) ou `z.` (projeto), formato `Nome \| Local \| Data` | Não é uma entidade própria, por isso não dá para filtrar nem agregar |
| Vários volumes | Uma ficha agrupa vários volumes, mesmo com cotas diferentes (ex.: `72117-19 V`) | Uma ficha pode ter várias cotas, o que afeta o preenchimento por cota |
| Secção / Cota | A secção (parte inicial da cota) é escrita à mão, separada da cota | Duplicação e risco de erro |
| Impressão | O nº da página não corresponde ao nº do registo; o botão "Imprimir" da barra imprime a base inteira | Propenso a erros |
| Ficha em papel | Impressa em papel de cor (cor do ano ou de exposição); o verso traz "Tratamento efetuado" | A ficha acompanha fisicamente a obra; é provável que tenha de continuar a existir |

### Glossário do domínio

- **Códigos da Situação Atual:**
  - `agu.trat`: aguarda tratamento.
  - `agu.exp`: aguarda exposição.
  - Nome do técnico: técnico responsável pela intervenção.
  - `ARM1`, `ARM2`, `ARM3`: armários.
  - `Cofre`: obra guardada em cofre.
  - Na saída: `DEVOLVIDO[, nome de quem recebeu]`.
- **Áreas:** `A.C.` é a Área de Conservação; `A.E.C.` é a Área de Encadernação (Corrente).
- **Exemplos de cota (secção + número + formato):** `CG 18004 V`, `P 72117-19 V`, `DS XVII-45`, `SC 5711 A`.
- **Datas:** a introdução rápida `ddmmaa` é convertida para `dd/mm/aaaa`. Convém manter, porque as utilizadoras estão habituadas.
- **Ficha de registo:** inclui uma checklist de proposta de tratamento, com colunas R/E:
  - Tratamento TOTAL/PARCIAL.
  - Obra: Documento avulso, Livro ou Outro.
  - Operações.
  - Encadernação.
  - Acondicionamento.
- **Relatórios usados na estatística:**
  - **Saídas AC/AE:** nº de volumes tratados e devolvidos.
  - **Tipo de Doc./Trat.:** tratamentos totais e parciais do corpo do livro, encadernações, documentos avulsos e acondicionamentos.
  - **Totais AC/AE:** nº de fólios tratados e restantes tarefas.
- **Mapa mensal (Excel):**
  - AC: Obras na AC, Entradas, Saídas, Nº Fólios (L/D), C. Livro (T/P), Encadernação (T/P), Doc. Avulso (T/P/L) e Acondicionamento.
  - AE: equivalentes da AE.
  - Outras colunas: Exposições, Visitas, Consultoria, Formação (recebida/dada), Higienização e Pragas.
- **Mapa mensal, blocos de monitorização:** "Monitorização/QUAR" e "Mapa da Unidade Orgânica".

### Implicação para o modelo de dados

É preciso separar a **Obra** (identificada pela cota, com dados vindos do catálogo) da **Entrada**, que é o registo de cada passagem pelo SCC. A cota é única no catálogo, mas a mesma obra pode passar várias vezes pelo serviço. É esta separação que responde a "esta obra já cá esteve?".

A situação e a localização devem passar a ser um histórico de movimentos, em vez de um campo de texto que é reescrito.

## ⚠️ Riscos e questões em aberto

- **Integração com o catálogo da BNP:** é o maior risco técnico. Falta saber que interface o catálogo disponibiliza (por exemplo SRU, Z39.50, OAI-PMH ou uma API) e quem na BNP a gere. Convém investigar cedo.
- **Anexos em falta:** não temos o ficheiro Access de 2026, que contém as tabelas, consultas e relatórios. Também falta o texto de requisitos "do tempo do João".
- **Migração:** quantas bases de anos anteriores existem? Um dos ecrãs mostra o registo `2010/1028`, por isso o histórico pode ir pelo menos até 2010.
- **Âmbito do mapa mensal:** as colunas Visitas, Formação, Higienização, Pragas e Consultoria parecem não vir da base de dados. Falta confirmar se entram no sistema novo.
- **"Mais recolha de informação":** a cliente ainda não disse que dados quer registar.
- **Infraestrutura:** número de utilizadores, uso em simultâneo, alojamento e restrições impostas pela informática da BNP.

## 🎯 Prioridade proposta

1. Uma base única para vários anos, com migração das bases antigas e pesquisa por cota (histórico da obra).
2. Relatórios por intervalo de datas e mapa estatístico mensal automático.
3. Preenchimento a partir do catálogo, com a investigação da integração a decorrer em paralelo desde o início.
