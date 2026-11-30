# Dashboard de Logística - Guia de implementação no Power BI

Siga estes passos para completar seu arquivo `DASH LOGISTICA.pbix` usando os dados de `BASE LOGISTICA.csv`.

## 1. Importação dos dados (Power Query)
1. Abra o Power BI Desktop.
2. Clique em **Get Data** > **Text/CSV**.
3. Selecione `BASE LOGISTICA.csv`.
4. Na prévia, confira se o delimitador está como **Semicolon (;)**.
5. Clique em **Transform Data**.
6. **Renomear a tabela:** mude o nome da tabela para `Fato_Logistica`.
7. **Formatar a data:**
   - Clique com o botão direito na coluna `Data` > **Change Type** > **Using Locale...**.
   - Tipo de dado: **Date**.
   - Locale: **Portuguese (Brazil)**.
8. **Formatar os números:**
   - Confira se `Volume`, `Valor Faturamento` e `Custo de Frete` estão como **Decimal Number**.
9. Clique em **Close & Apply**.

## 2. Medidas DAX
Crie uma nova tabela para as medidas ou adicione estas à sua tabela `Fato_Logistica`:

```dax
-- FINANCIALS
Faturamento Total = SUM('Fato_Logistica'[Valor Faturamento])

Custo Frete Total = SUM('Fato_Logistica'[Custo de Frete])

Lucro Bruto = [Faturamento Total] - [Custo Frete Total]

Margem Percentual = DIVIDE([Lucro Bruto], [Faturamento Total], 0)

Custo Logístico % = DIVIDE([Custo Frete Total], [Faturamento Total], 0)

-- LOGISTICS KPIs
Volume Total = SUM('Fato_Logistica'[Volume])

KPI Rotas = 
DISTINCTCOUNTNOBLANK(
    CONCATENATE('Fato_Logistica'[Estado_Origem], 
    CONCATENATE("-", 'Fato_Logistica'[Estado_Destino]))
)

-- SIMULATED KPIs (Based on available data)
Lead Time Médio = 
AVERAGEX(
    'Fato_Logistica',
    DATEDIFF(
        'Fato_Logistica'[Data], 
        'Fato_Logistica'[Data] + ROUND(RAND() * 5 + 1, 0), -- Simulated delivery logic
        DAY
    )
)

Ocupação Frota = 
DIVIDE(
    [Volume Total], 
    DISTINCTCOUNT('Fato_Logistica'[Transportadora]) * 1000, -- Assuming 1000 unit capacity per carrier
    0
)

Atrasos = 
COUNTROWS(
    FILTER(
        'Fato_Logistica',
        'Fato_Logistica'[Volume] > 400 -- Simple logic: large volumes tend to delay
    )
)
```

## 3. Mapeamento das visualizações
- **Mapa:** use "Filled Map" ou "Azure Map". Use `Estado_Destino` como Location. Use `Faturamento Total` como Tooltip.
- **Cards de KPI:** use `Faturamento Total`, `Margem Percentual`, `Volume Total` e `Lead Time Médio`.
- **Gráfico de barras:** `Transportadora` vs `Custo Frete Total`.
- **Gráfico de linhas:** `Mes` vs `Faturamento Total` (confira se uma tabela de calendário está conectada para a inteligência de tempo).

## 4. Configuração do tema
- Vá para a aba **View** > clique no dropdown > **Browse for themes**.
- Use o tema **Dark** ou crie um personalizado com:
  - Fundo: `#14161d`
  - Destaque 1: `#81ecff` (ciano)
  - Destaque 2: `#b085ff` (roxo)
