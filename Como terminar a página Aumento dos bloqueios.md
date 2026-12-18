# Página "Aumento dos bloqueios": como terminar no seu Power BI

O arquivo `Dash-Observabilidade-AntiSpoofing-AntiSpam - com Aumento dos bloqueios.pbix` é o seu `.pbix` mais atual com a página nova no fim. As outras três páginas e os dados estão exatamente como no arquivo que você me mandou.

**O que mudou nesta versão** (pedido de 17/12): no lugar da tabela de rotas, embaixo, entrou o bloco da **operadora do número de A**:
- à esquerda, o comparativo da **Vivo SMP, TIM SMP e Claro SMP** com o período anterior;
- à direita, as **outras operadoras**: se houve bloqueio e quais.

Descarte o `.pbix` e o script da versão anterior. Se você já tinha aplicado o script anterior em algum arquivo, comece de novo por este `.pbix`.

## 1. Organizar o SharePoint (uma vez)

Hoje o painel lê duas pastas do site Interconexao.TMBNL, sempre o `.csv` mais recente de cada uma: **AntiSpoofing** e **AntiSpam**. A planilha de configuração vai numa terceira pasta, no mesmo lugar das outras duas:

```
(a mesma biblioteca de hoje)
├── AntiSpoofing     → extrações .csv do Anti-Spoofing (como hoje)
├── AntiSpam         → extrações .csv do Anti-Spam (como hoje)
└── ConfigBloqueio   → planilha de configuração de bloqueio (.xlsx)
```

1. Crie a pasta **ConfigBloqueio** ao lado de AntiSpoofing e AntiSpam.
2. Salve a planilha nela em `.xlsx`. Os dados ficam na **primeira aba**. O título e as notas em cima podem continuar: a consulta acha sozinha a linha que tem "ROTA ENTRADA".
3. Mantenha os nomes das colunas: OPERADORA, TRAFEGO, ROTA ENTRADA, IPX, AS DE ITX, PERMITE, BLOQUEIA, TIPO BLOQUEIO, REGRA e INR2 ATUAL.
4. Para atualizar a configuração, substitua o arquivo. Vale sempre o `.xlsx` mais recente da pasta.

Não coloque a planilha dentro de AntiSpoofing ou de AntiSpam, nem `.csv` dentro de ConfigBloqueio.

A planilha alimenta os filtros **Operadora da rota**, **Tipo de rota** e **Tipo de bloqueio**. Enquanto a pasta não existir, **a atualização automática continua funcionando**:
- a página mostra os números normalmente;
- os filtros Tipo de rota e Tipo de bloqueio mostram só "Sem configuração" (é o sinal de que a planilha não foi lida);
- a operadora da rota vem da extração, como nas outras páginas.

## 2. Aplicar o script do modelo (uns 5 minutos)

1. Abra o arquivo novo no Power BI Desktop.
2. Confira no painel **Dados** que a tabela `Antispoofing` tem a coluna **Operadora de origem** (é a operadora do número de A). Se não tiver, pare e me avise.
3. No menu da esquerda, clique em **Exibição TMDL** (ícone com `</>`). Se ela não aparecer: **Arquivo** > **Opções e configurações** > **Opções** > **Recursos em versão prévia**, marque **Exibição TMDL**, feche o Power BI e abra o arquivo de novo.
4. Abra `Aumento dos bloqueios - script do modelo.tmdl` no Bloco de Notas, selecione tudo (Ctrl+A) e copie (Ctrl+C).
5. Na Exibição TMDL, cole (Ctrl+V) e clique em **Aplicar**.
6. **Página Inicial** > **Atualizar**.

Até você aplicar o script, os visuais da página nova mostram erro. É normal.

O script **só acrescenta**:
- 5 tabelas: Config bloqueio, Rotas, Tipos de bloqueio, Janela e Operadoras do número A;
- 3 relações;
- 1 coluna no Calendario (`Dia (rótulo)`, por exemplo "seg 02/11");
- 23 medidas na tabela Medidas, na pasta "Aumento dos bloqueios".

Não muda nada do que já existe.

## 3. Conferir e publicar

1. Na página "Aumento dos bloqueios", deixe **7 dias** marcado. Confira o texto embaixo do título, com as datas comparadas, e os três cartões.
2. Embaixo, a linha de texto mostra como as bloqueadas do período atual se dividem pela operadora do número de A. As barras mostram Vivo SMP, TIM SMP e Claro SMP, e a tabela da direita mostra as outras operadoras.
3. Clique na barra da **TIM SMP**. O gráfico por dia e a tabela de operadoras da rota passam a mostrar só os bloqueios de número de A da TIM SMP, e você vê em que rotas eles cresceram. Clique de novo para voltar.
4. Antes de salvar, limpe os quatro filtros de cima e deixe **7 dias** marcado.
5. **Salve com o nome do relatório publicado** (**Arquivo** > **Salvar como**), sem o "(1)" e sem o "- com Aumento dos bloqueios". Com outro nome, o Power BI cria um relatório novo em vez de substituir o atual.
6. **Página Inicial** > **Publicar** > o mesmo workspace > **Substituir**, pela conta que publicou o painel.

## Regras da página

**Períodos e cálculos**
- **Período atual**: os últimos 7, 15 ou 30 dias com dados (botões; o padrão é 7). Termina no último dia da extração do Anti-Spoofing.
- **Período anterior**: os mesmos N dias logo antes. Com 7 dias, por exemplo, 02/11 a 08/11 contra 26/10 a 01/11.
- **Variação** = bloqueadas no período atual − bloqueadas no período anterior. **Variação %** = variação ÷ período anterior.
- **Gráfico por dia**: cada dia do período atual (azul) aparece com o dia correspondente do período anterior (cinza). Com 7 dias, é o mesmo dia da semana anterior. Com 15 e 30, é o dia 15 ou 30 dias antes, que pode cair em outro dia da semana.

**Duas "operadoras" na página**
- **Operadora da rota** (filtro de cima e tabela da direita): quem entrega a chamada na rota de entrada. Vem da planilha de configuração; rota fora da planilha usa a operadora da extração. A tabela é ordenada pela variação em número de chamadas, não pela %.
- **Operadora do número de A** (bloco de baixo): a dona do número de origem da chamada, coluna `Operadora de origem` da extração. É a operadora que as regras da planilha citam: "RETIRA Nº A VIVO SMP/TIM SMP/CLARO SMP" e "Número de A qualquer operadora EXCETO Vivo SMP/TIM SMP/Claro SMP".

**Bloco de baixo: operadora do número de A**
- **Vivo SMP, TIM SMP e Claro SMP** são os códigos **VIVO**, **TIM** e **CLARO** da extração. Os fixos vêm com outros códigos (VIVOF, TIMF, EBT...) e ficam em "outras operadoras".
  - **Confira se essa leitura dos códigos está certa.** Para mudar, abra a tabela `Operadoras do número A` e edite a lista no começo da fórmula.
- **Barras**: em cinza, o período anterior; em azul, o atual, com a variação entre parênteses: "4,7 mi (−31,0%)". As três operadoras aparecem sempre, com 0 quando não houve bloqueio.
- **Tabela das outras operadoras**:
  - O subtítulo responde se houve bloqueio: "Sim: 283 operadoras no período atual..." ou "Não...".
  - A tabela lista só as operadoras com ao menos uma chamada bloqueada em um dos dois períodos, da que mais teve bloqueio no período atual para a que menos teve.
  - **Principal motivo**: o motivo com mais chamadas bloqueadas daquela operadora, somando os dois períodos.
  - Os nomes são os códigos da extração (DATOR, SURF, TLF...).
- **Sem operadora identificada**: quando a extração traz "Sem informação" no lugar da operadora do número de A. São cerca de 88% das bloqueadas, quase todas do motivo "Número de origem sem operadora atribuída". Elas não entram nas barras nem na tabela. A linha de texto em cima do bloco mostra quanto é, para a conta fechar com os cartões.

**Limite**
- A página é **só Anti-Spoofing**: a extração do Anti-Spam não traz rota nem operadora.
- A tabela de rotas, com a REGRA da planilha, saiu da página, como você pediu. Os dados da planilha continuam no modelo e ela pode voltar, se precisar.

## O que foi testado

O teste usou um modelo igual ao do painel, com as extrações de 19/10 a 08/11 (operadora do número de A real) e uma planilha de teste:
- **Script**: aplicado, só acrescentou e não mudou nada do que existia. O modelo processou sem dependência circular.
- **Totais**: com 7 dias, 75,0 mi no período anterior e 69,9 mi no atual, −5,2 mi (−6,9%) de variação. Batem com a soma direta da extração.
- **Vivo, TIM e Claro SMP** (02/11 a 08/11 contra 26/10 a 01/11), iguais à conta feita direto no `.csv`:

  | Operadora | Período anterior | Período atual | Variação |
  |---|---|---|---|
  | Vivo SMP | 6,7 mi | 4,7 mi | −31,0% |
  | TIM SMP | 768,2 mil | 1,5 mi | +88,9% |
  | Claro SMP | 404,3 mil | 1,2 mi | +190,3% |

- **Outras operadoras**: 821,4 mil → 1,0 mi; 283 com bloqueio no período atual. A lista, os motivos e as somas batem com o `.csv`.
- **Grupos**: SMP + outras + sem operadora identificada = o total dos cartões, nos dois períodos.
- **Filtros e cliques**: filtro de operadora da rota (OI) e de rota (TIM025I); rota sem nenhum bloqueio mostra as três barras com 0 e "Não" no subtítulo; clique na TIM SMP filtra a tabela de operadoras da rota.

**Não testado**:
- a leitura da planilha real no SharePoint (o Power Query só roda dentro do Power BI);
- a página aberta na tela do Power BI.
