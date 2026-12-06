# Investigação e Pesquisa (Deep Research / Contexto)

## 🔍 Contexto

- **Cliente:** Serviço de Conservação das Coleções (SCC), Biblioteca Nacional de Portugal (BNP).
- **Interlocutora:** Liliana Silva, Coordenadora do SCC.
- **Sistema atual:** base de dados Microsoft Access "Livro de Registos AAAA". É criada uma base nova por cada ano. Há ainda vários ficheiros Excel à parte.
- **Áreas servidas:** AC (Área de Conservação) e AE / A.E.C. (Área de Encadernação, "Corrente"). Na base aparecem também nomes antigos: ACR (Conservação e Restauro) e AAMC (Manutenção de Coleções).
- **Fontes:**
  - [`inicial_email.MD`](../inicial_email.MD): email de 2026-12-04, enviado com cópia para `conservacao@`.
  - `01_…`, `02_…` e `03_…Procedimento….pdf`: registo, relatórios e estatística mensal.
  - `dados/Proposta Técnica para o Novo Sistema de Gestão de Informação do SCC.pdf`: requisitos escritos "do tempo do João". **Não está no Git.**
  - `dados/2026.accdb`: a base Access de 2026. **Não está no Git, porque contém dados reais e nomes de pessoas.**

## 📊 O que a cliente pede

### No email

1. **Preencher a ficha a partir da cota.** Ao introduzir a cota, o título e os outros campos vêm do catálogo da BNP. Hoje são copiados à mão do Catálogo Geral.
2. **Relatórios para qualquer intervalo de datas.** Hoje os relatórios contam sempre de 1 de janeiro até à data de emissão.
3. **Uma base para todos os anos, com o histórico de cada obra.** "Todos os anos temos de fazer livros novos exatamente por isso". Para saber se uma obra já veio ao restauro, é preciso abrir os livros um a um.
4. **Acabar com o cálculo manual da estatística mensal.** O procedimento 03 obriga a subtrair os acumulados de um mês aos do mês anterior, à mão, num Excel.

### Na Proposta Técnica: cinco módulos

| # | Módulo | Conteúdo |
|---|--------|----------|
| 1 | **Registo de Tratamentos** | O "livro" atual, com acrescentos: **estado físico da obra** (campo novo); Projeto separado de Exposição; Observações para o motivo da intervenção; Área preenchida automaticamente pela cota; **anexos** (imagens, ficha de colação); relatórios por qualquer campo (secção, ano, exposição, projeto) para a estatística e o QUAR; vocabulários controlados |
| 2 | **Exposições** | Processo de cedência: pedido, ofício, courier, cotas, contactos e transitário, imagens da montagem e do estado da obra, datas de saída e regresso. Verificação de que nenhum documento está em falta (pedido, aceitação, formulários, relatórios, seguros) |
| 3 | **Expurgo** | Câmara de expurgo: fecho e abertura, conteúdo, quantidades, empacotamento, responsável, devolução. Fila de espera. Quantidades divisíveis, porque uma doação pode chegar em várias vezes. Impressão para assinatura ou validação digital |
| 4 | **Armadilhas** | Monitorização mensal por piso e por armadilha: número e tipo de espécies. A data da monitorização é um indicador de objetivo. Relatórios por mês, piso e tipologia |
| 5 | **Inventário** | Materiais e equipamentos do laboratório: entradas, saídas, abates, alerta de últimas unidades, necessidade de compra, fornecedores e histórico de compras |

Os módulos 3 e 4 alimentam a coluna "Pragas" do mapa mensal (armadilhas substituídas, câmaras de expurgo). Higienização, Visitas, Formação e Consultoria continuam sem módulo.

## 🧠 Descobertas

### Análise da base `2026.accdb` (feita com mdbtools)

- **Volume:**
  - 906 registos. **Só 650 são de 2026.** Os outros 256 vêm de anos anteriores: 2025 (164), 2024 (75), 2023 (8) e alguns de 2010 a 2022.
  - A tabela `Erros ao colar` mostra que a passagem de ano é feita **copiando e colando à mão** os registos em curso para a base nova.
  - 383 registos (42%) não têm data de saída, ou seja, estão em curso.
  - 1 422 volumes no total.
- **Peso das áreas:**
  - A AE tem cerca de 70% das entradas (`Encadernação Corrente` = x).
  - A AC tem cerca de 30% (`Restauro` = x).
  - A área é marcada com um "x" num campo de texto, não com um campo próprio.
- **Tabela principal (`Livro de Registos`, 60 colunas):** cerca de 40 colunas **nunca são preenchidas** (0%).
  - É o caso das colunas de tratamento (Restauro Total, Limpeza, Caixa…), de Observações, Técnicos, Expurgo, Saída/Entrada BN, Microfilme e CDU.
  - Na prática, a ficha impressa serve de checklist em papel. O que se regista fica nas subtabelas.
- **Onde estão os dados de tratamento:**
  - **Tipo de documento e tipo de tratamento:** `TipoTratDocACR` para a AC (180 linhas) e `TipoDocTratAEC` para a AE (780 linhas).
  - **Tarefas e quantidades:** `TrabalhoEfectuadoAC` (771 linhas) e `TrabalhoEfectuadoAEC` (2 521 linhas).
  - **Fólios:** são registados como uma "tarefa" com quantidade (`120- Nº de FÓLIOS tratados`, `122- NºFÓLIOS externos`).
  - **Problema para o pedido 2:** **as subtabelas não têm data.** Um tratamento só tem a data da entrada ou da saída do registo a que pertence. Por isso os relatórios só sabem contar "tudo o que está no ficheiro", e daí a necessidade de um ficheiro por ano.
  - É preciso decidir que data conta para a estatística.
- **Relatórios:** fontes `RelatórioSaídasAC`, `OvRelatórioSaídasAEC`, `OvTipoTratDocAC`, `OvTipoDocTratAEC`, `OvTrabEfectuadoAEC`, `EntradasAC/AEC` e `Lista AC/AEC`.
  - O mdbtools não consegue ler os filtros dos relatórios. Nenhuma das consultas tem filtro de data.
  - Há consultas antigas que estão partidas: `Lista de Microfilmagem` e o relatório `Tarefas` apontam para tabelas que já não existem.
- **Duas datas de saída:** `Saída` (preenchida em 57% dos registos) e `SaídaACR` (9%). O significado da segunda está por confirmar.

### Qualidade dos dados (importa para a migração)

- **Secção:** é texto livre, apesar de existir uma tabela `Secção` com 58 valores. Há maiúsculas e minúsculas misturadas (`L` / `l`, `HG` / `hg`, `SA` / `sa`, `PBA` / `pba`) e valores como `s/cota`.
- **Origem (38 valores):** mistura serviços ("Fundo Geral", "Reservados") com nomes de pessoas.
- **Vocabulário de tarefas (`TarefasAC/AEC`, 160 valores):** mistura códigos de tarefa (`109- Restauro manual polpa`, `2504- Enc.Empaste…`) com nomes de exposições e projetos (`X. ManhãSubmers/…`, `z. PROJETO - …`) e entidades (`Particular - Tribunal de Contas`).
- **Tipo de tratamento:** inclui valores que não são tratamentos (`3 Livro`, `5 Exposição`, `6 Projecto`). Por exemplo, o acondicionamento aparece registado como `4 Acondicionamento | 3 Livro`.
- **Campo `Volumes`:** é usado para dizer quem entregou a obra (ex.: `seleção pisos`), como o procedimento manda, mas o nome do campo não o diz.
- **Exposição / Projeto:** o procedimento pede os prefixos `x.` e `z.`, mas os dados usam sobretudo `PROJETO - …` e `Nome/Local/data` sem prefixo.
- **Situação Actual:** a formatação varia (`AC|2024 - agu.trat; 2025 - COFRE` e `AC|2024 -agu.trat; …`). Na saída fica `DEVOLVIDO, <nome>`.
- **Títulos:** alguns têm tabulações no início ou valores genéricos (`miscelanea`).
- **Cotas repetidas no mesmo ano:** 7 (secção + cota iguais).

### Fragilidades do processo atual

| Área | Situação atual | Problema |
|------|----------------|----------|
| Nº de registo | Escrito à mão, formato `AAAA/xxxx` | É preciso ir ver o último número usado |
| Passagem de ano | Base nova por ano; os registos em curso são copiados e colados | Erros na cópia; histórico partido por vários ficheiros |
| Situação Atual | Texto livre que acumula o histórico | Na saída o texto é substituído por "DEVOLVIDO", o que apaga o histórico |
| Vários volumes | Uma ficha com várias cotas (ex.: `72117-19 V`) | Complica o preenchimento por cota |
| Impressão | O nº da página não corresponde ao nº do registo; o botão "Imprimir" da barra imprime tudo | Propenso a erros |
| Ficha em papel | Papel de cor (ano ou exposição); o verso traz "Tratamento efetuado" | Provavelmente tem de continuar a existir |

### Implicações para o modelo de dados

- **Obra separada de Entrada:** a Obra é identificada pela cota e os seus dados vêm do catálogo. A Entrada é cada passagem pelo SCC.
- **Volumes:** uma entrada pode ter vários volumes ou cotas.
- **Situação:** passa a ser um histórico de movimentos, em vez de um texto que é reescrito.
- **Tratamentos com data própria:** é a condição para haver relatórios por intervalo de datas.
- **Vocabulários controlados e separados:** tipo de documento, tipo de tratamento, tarefa, exposição, projeto, origem e secção. A limpeza tem de ser validada pelo SCC.
- **Área:** passa a ser um campo próprio (AC ou AE), em vez de um "x" num texto.
- **Anexos:** é preciso armazenar ficheiros, o que afeta todos os módulos.

### Glossário do domínio

- **Códigos da Situação Atual:**
  - `agu.trat`: aguarda tratamento.
  - `agu.exp`: aguarda exposição.
  - Nome do técnico: técnico responsável pela intervenção.
  - `ARM1`, `ARM2`, `ARM3`: armários.
  - `COFRE`: obra guardada em cofre.
  - Também aparecem `ARQ1` e `EXPM`, cujo significado está por confirmar.
  - Na saída: `DEVOLVIDO[, nome de quem recebeu]`.
- **Áreas:** `A.C.` é a Área de Conservação; `A.E.C.` é a Área de Encadernação (Corrente).
- **Exemplos de cota (secção + número + formato):** `CG 18004 V`, `P 72117-19 V`, `DS XVII-45`, `SC 5711 A`.
- **Datas:** a introdução rápida `ddmmaa` é convertida para `dd/mm/aaaa`. Convém manter.
- **Tipo de documento:**
  - 1 Corpo do Livro.
  - 2 Documento Avulso.
  - 3 Encadernação.
  - 4 Acondicionamento (4.1 Acondicionamento Externo).
- **Tipo de tratamento:**
  - x.1 Total.
  - x.2 Parcial.
  - x.3 Externo.
  - 7 Sem Intervenção.
- **Relatórios usados na estatística:**
  - **Saídas AC/AE:** volumes tratados e devolvidos.
  - **Tipo de Doc./Trat.:** tratamentos por tipologia.
  - **Totais AC/AE:** fólios tratados e restantes tarefas.

## ⚠️ Riscos e questões em aberto

- **Integração com o catálogo da BNP:** é o maior risco técnico do pedido 1. Falta confirmar a interface disponível (SRU, Z39.50, OAI-PMH ou API). O catálogo é gerido pela DSSI.
- **Que data conta para a estatística:** a data de saída da obra ou a data de cada tratamento? Com que granularidade?
- **Bases dos anos anteriores:** quantas existem, onde estão, e se as tabelas são iguais de ano para ano. São necessárias para o histórico completo.
- **Duplicação nas passagens de ano:** os registos copiados para o ano seguinte levam consigo os tratamentos já feitos? Se sim, há risco de os contar duas vezes na migração.
- **Por esclarecer:** o significado de `SaídaACR`, `ARQ1` e `EXPM`.
- **Âmbito:**
  - A ordem dos cinco módulos.
  - Se Higienização, Visitas, Formação e Consultoria entram no sistema.
- **Infraestrutura:** número de utilizadores, uso em simultâneo, alojamento e armazenamento de anexos.

## 🎯 Faseamento proposto

1. **Registo de Tratamentos.** Base única para vários anos, migração das bases antigas com limpeza dos vocabulários, pesquisa por cota, relatórios por intervalo de datas e mapa mensal automático. A integração com o catálogo é investigada em paralelo desde o início.
2. **Exposições**, que se liga diretamente aos registos de obras.
3. **Expurgo e Armadilhas**, que fecham a coluna "Pragas" do mapa mensal.
4. **Inventário de materiais e equipamentos**, o módulo mais independente.
