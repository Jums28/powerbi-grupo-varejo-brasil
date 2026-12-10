# 📊 Grupo Varejo Brasil: Dashboard de Vendas no Power BI

Relatório gerencial de vendas desenvolvido no **Power BI Desktop** durante o curso Profissão: Cientista de Dados da EBAC. O relatório analisa cerca de **1,4 milhão de pedidos** de um grupo varejista brasileiro entre **2019 e 2021**.

![Análise de Vendas](pbi_analise_vendas.png)

## 🎯 Objetivo

Dar à gestão uma visão completa das vendas:

- Como as vendas evoluem mês a mês e no acumulado do ano?
- Quais departamentos e regiões vendem mais?
- A empresa está batendo a meta anual?
- Como o resultado varia por estado, faixa de idade e sexo do cliente?

## 🗂️ Dados e modelagem

| Tabela | Tipo | Conteúdo |
|---|---|---|
| `tbPedido` | Fato | Pedidos com data e forma/condição de pagamento (~1,4 mi linhas) |
| `tbPedidoDet` | Fato | Itens do pedido: produto, quantidade, valor unitário e desconto |
| `tbPedidoMetaDados` | Apoio | Estado, idade e sexo do cliente de cada pedido |
| `tbProduto` | Dimensão | 139 produtos |
| `tbDepto` | Dimensão | 10 departamentos (Celulares, Informática, Games...) |
| `tbMetaAno` | Dimensão | Meta de vendas por ano (planilha Excel) |

```mermaid
erDiagram
    tbDepto ||--o{ tbProduto : CodDepto
    tbProduto ||--o{ tbPedidoDet : CodProduto
    tbPedido ||--o{ tbPedidoDet : NroPedido
    tbMetaAno ||--o{ tbPedido : Ano
```

### Tratamento no Power Query

- Importação de CSVs (separador `;`, UTF-8) e de uma planilha Excel de metas.
- Criação das colunas **AnoMes** (ex.: `2020-Janeiro`) e **Ordem** (`202001`) para exibir e ordenar o período corretamente.
- Coluna condicional que classifica cada **UF na sua região** (Norte, Nordeste, Centro-Oeste, Sudeste e Sul).
- Tabelas auxiliares para os filtros de estado, idade, sexo e região.

## 🧮 Medidas DAX

| Medida | O que calcula |
|---|---|
| `Valor da Venda` | `SUMX` de (valor unitário × quantidade) − desconto do item |
| `Quantidade` | Total de itens vendidos |
| `Percentual` | Participação no total com `CALCULATE` + `ALL` |
| `TotalAcumulado` | Acumulado no ano com `TOTALYTD` |
| `Variacao` | Variação em relação ao mês anterior com `PARALLELPERIOD` |
| `Media` | Ticket médio por item com `AVERAGEX` |
| `ValorSelecionado` | Métrica dinâmica com `SWITCH`: o usuário escolhe ver quantidade, valor ou percentual |
| Medidas por departamento | `CALCULATE` com filtro por departamento para comparar Celulares, TV e Áudio, Informática e os demais |
| Navegação com acesso restrito | `USERNAME()` define o texto, a cor e o destino de um botão conforme o usuário logado |

## 📑 Páginas do relatório

1. **Análise de Vendas:** vendas por mês, treemap por departamento e filtros por período, estado, idade, sexo, região e departamento.
2. **Ranking por Departamento:** funis de quantidade, valor e percentual por departamento.
3. **Ranking por Região:** gráfico com seletor de métrica (quantidade, valor ou percentual).
4. **Análise Departamentos (Top 3):** evolução mensal de Celulares, TV e Áudio, Informática e demais departamentos, em colunas e linhas.
5. **Meta de Vendas:** velocímetros com o realizado contra a meta de cada ano e o acumulado do ano.
6. **Variação Mensal:** matrizes por região e por departamento, ano a ano e mês a mês.
7. **Relatório Gerencial (acesso restrito):** gráfico de dispersão animado (valor × ticket médio por departamento ao longo dos meses). O botão que leva a esta página só aparece para usuários autorizados.
8. **Dicas de ferramenta:** páginas de tooltip com a participação por departamento e por produto.

## 🖼️ Telas

**Meta de Vendas:** realizado contra a meta anual e acumulado do ano

![Meta de Vendas](pbi_meta_vendas.png)

**Ranking por Região:** o usuário escolhe a métrica (percentual, quantidade ou valor)

![Ranking por Região](pbi_ranking_regiao.png)

**Análise dos principais departamentos:** evolução mensal

![Análise Depto Top 3](pbi_top3.png)

## 🛠️ Ferramentas

- Power BI Desktop
- Power Query (linguagem M)
- DAX
- Modelagem dimensional

> O arquivo `.pbix` (cerca de 180 MB) não está no repositório porque passa do limite de tamanho do GitHub.

---

👩‍💻 Desenvolvido por **Juliana Marques**, Cientista de Dados formada pela EBAC · [LinkedIn](https://www.linkedin.com/in/juliana-marques-564890322) · [GitHub](https://github.com/Jums28)
