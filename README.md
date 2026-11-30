<p align="center">
  <img src="docs/banner.svg" alt="Dashboard de Logística em Power BI" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-Desktop-f2c811?logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-time%20intelligence-e97627" alt="DAX">
  <img src="https://img.shields.io/badge/PBIP-git%20friendly-2a78d6" alt="PBIP">
</p>

> Um dashboard executivo de logística: faturamento, custo, margem, volume e acumulado do ano por transportadora, com um mapa de fluxos entre estados. O relatório é salvo no formato de texto PBIP, então cada medida e visual fica legível e comparável no git.

![Protótipo HTML preenchido a partir do CSV](docs/prototype.png)

<sub>O protótipo HTML do layout (<code>DASH LOGISTICA.html</code>). Todo número nele é calculado a partir de <code>BASE LOGISTICA.csv</code> por <a href="scripts/build_prototype.py">scripts/build_prototype.py</a>, então bate com o relatório do Power BI; o primeiro rascunho usava valores de preenchimento.</sub>

## O que está no dashboard

| Visual | Conteúdo |
|---|---|
| Cards de KPI | Faturamento, margem, ticket médio, volume transportado, faturamento YTD, faturamento YoY % |
| Mapa | Estados de origem e destino (Azure Maps) |
| Gráfico por transportadora | Comparação entre transportadoras |
| Gráfico mensal | Tendência ao longo dos meses |

## DAX

```dax
Faturamento YTD = TOTALYTD([Faturamento Total], 'BASE LOGISTICA'[Data])

Faturamento YoY % =
    VAR fat_atual   = [Faturamento Total]
    VAR fat_ano_ant = CALCULATE([Faturamento Total], SAMEPERIODLASTYEAR('BASE LOGISTICA'[Data]))
    RETURN DIVIDE(fat_atual - fat_ano_ant, fat_ano_ant, 0)

Ticket Médio          = DIVIDE([Faturamento Total], [Volume Total], 0)
Faturamento por Viagem = DIVIDE([Faturamento Total], COUNTROWS('BASE LOGISTICA'), 0)
```

`DIVIDE` com fallback para zero em tudo, então um filtro vazio mostra 0 em vez de erro. A construção passo a passo (importação no Power Query, medidas, visuais) está em [`DAX_LOGISTICS_GUIDE.md`](DAX_LOGISTICS_GUIDE.md).

## Dados

`BASE LOGISTICA.csv` tem 200 embarques sintéticos de 2025: data, transportadora, cliente, estado de origem e destino, volume, faturamento e custo de frete. Alguns nomes de transportadoras são marcas brasileiras reais usadas como rótulos; todos os valores são inventados.

![Faturamento por transportadora](docs/revenue_by_carrier.png)

<sub>Gerado a partir do CSV por <a href="scripts/chart_revenue_by_carrier.py">scripts/chart_revenue_by_carrier.py</a>, com a mesma agregação do visual por transportadora no relatório. O custo de frete fica em cerca de 50% do faturamento para toda transportadora porque os dados sintéticos foram gerados assim; com dados reais este é o gráfico que mostraria quais transportadoras corroem a margem.</sub>

## Estrutura do repositório

```
LOGISTICA/                     versão atual do relatório (PBIP)
  DASH LOGISTICA.Report/       páginas e visuais como JSON
  DASH LOGISTICA.SemanticModel/ tabelas e medidas DAX como TMDL
DASH LOGISTICA.pbix            o mesmo relatório como um único arquivo binário
DASH LOGISTICA.html            protótipo HTML do layout do dashboard, números a partir do CSV
scripts/                       construtor do protótipo e do gráfico, ambos calculados a partir do CSV
DAX_LOGISTICS_GUIDE.md         guia de construção
```

Abra `LOGISTICA/DASH LOGISTICA.pbip` no Power BI Desktop (o suporte a PBIP vem habilitado por padrão nas versões atuais).

## Por que PBIP

Um `.pbix` é um zip: o git vê um blob binário e uma revisão de código não mostra nada. O PBIP guarda o modelo como TMDL e o relatório como JSON, então uma medida alterada aparece como um diff de uma linha, e o relatório pode ser revisado como código.

## Limitações

- Uma tabela plana mais as tabelas de data automáticas do Power BI; ainda não há dimensão separada de data ou de transportadora. Um esquema estrela de verdade é o próximo passo.
- Dados sintéticos, pequenos de propósito. Cobrem só 2025, então a medida YoY retorna 0 até um segundo ano ser carregado.
- O CSV tem um problema de qualidade de dados que o relatório não captura: 11 embarques vão para o estado de destino `MD`, que não é um código de estado brasileiro. Uma etapa de validação no Power Query (ou a montante) deveria rejeitar ou mapear isso.
- As formas de estado no mapa do protótipo HTML são esquemáticas, não fronteiras reais.

## Autor

**Silvano Moraes de Souza**, Engenheiro de Software · Python, APIs, automação e dados em produção
[LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [GitHub](https://github.com/silvano-moraes-de-souza)
