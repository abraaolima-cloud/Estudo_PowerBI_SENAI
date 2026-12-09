<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:F2C811&height=150&section=header&text=Power%20BI%20%C2%B7%20SENAI&fontSize=36&fontColor=ffffff&desc=6%20relat%C3%B3rios%20do%20curso%2C%20de%20vendas%20a%20manuten%C3%A7%C3%A3o%20preditiva&descAlignY=75&descSize=16" width="100%"/>

<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
<img src="https://img.shields.io/badge/DAX-0F2027?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Machine%20Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>

</div>

Relatórios que construí no curso de **Power BI do SENAI**. Cada exercício parte de uma base de dados e de um layout proposto e termina num relatório `.pbix`. Nos dois últimos, um notebook em Python prepara os dados e gera as previsões que o painel mostra.

## 📊 Exercícios

| # | Tema | Base | Relatório |
|---|---|---|---|
| 1 | 🛒 **Pedidos e vendas** por região, estado, vendedor e produto | [`basePedidos.csv`](exercicio1/basePedidos.csv) | [`exercicio1.pbix`](exercicio1/exercicio1.pbix) |
| 2 | 🚚 **Supply chain** e entregas | [`baseSupplyChain.xlsx`](exercicio2/baseSupplyChain.xlsx) | [`relatorio_SupplyChain.pbix`](exercicio2/relatorio_SupplyChain.pbix) |
| 3 | 👥 **RH**: quadro de pessoal e idade | layout em [`exercicio3/Layout`](exercicio3/Layout) | [`Relatorio_RH.pbix`](exercicio3/Relatorio_RH.pbix) |
| 4 | 📣 **Campanhas de marketing** | [`baseDadosCampanha.xlsx`](exercicio4/base/baseDadosCampanha.xlsx) | [`Relatório_Campanha_MKT.pbix`](exercicio4/powerbi) |
| 5 | 🏭 **Manutenção preditiva**: sensores, máquinas e ordens de manutenção | [`exercicio5/base`](exercicio5/base) | [notebook](exercicio5/notebook/notebook_manutencao_preditiva.ipynb) + [`Relatório_manutenção.pbix`](exercicio5/powerbi) |
| 6 | ⏱️ **Previsão de atrasos** nas entregas | [`exercicio6/base_notebook`](exercicio6/base_notebook) | [notebook](exercicio6/scrpt/notebook_previsao_atrasos_aluno.ipynb) + [`Relatório_entregas.pbix`](exercicio6/PowerBi) |

## 🏭 Destaque: manutenção preditiva

Juntei as leituras dos sensores com o histórico de manutenção, treinei um modelo para avisar com antecedência os dias com risco de falha e levei o resultado para o Power BI.

| Indicador do modelo | Valor |
|---|---:|
| Acerto geral | 96% |
| Poder de separar dias com falha (AUC) | 0,88 |
| Dias com falha avisados pelo modelo | 43% |

```mermaid
flowchart LR
    A[(Sensores, máquinas<br/>e ordens de manutenção)] --> B[Notebook Python<br/>tratamento + modelo]
    B --> C[Previsões e<br/>métricas em CSV]
    C --> D[📊 Power BI<br/>painel de risco por máquina]
```

## 🖼️ Como ficou

### 🛒 Pedidos e vendas

<img src="prints/ex1-1.png" width="100%"/>

<details>
<summary>Ver mais 3 página(s)</summary>

<img src="prints/ex1-2.png" width="100%"/>

<img src="prints/ex1-4.png" width="100%"/>

<img src="prints/ex1-5.png" width="100%"/>

</details>

### 🚚 Supply chain

<img src="prints/ex2-1.png" width="100%"/>

<details>
<summary>Ver mais 1 página(s)</summary>

<img src="prints/ex2-2.png" width="100%"/>

</details>

### 👥 RH

<img src="prints/ex3-2.png" width="100%"/>

<details>
<summary>Ver mais 1 página(s)</summary>

<img src="prints/ex3-3.png" width="100%"/>

</details>

### 📣 Campanhas de marketing

<img src="prints/ex4-1.png" width="100%"/>

<details>
<summary>Ver mais 2 página(s)</summary>

<img src="prints/ex4-2.png" width="100%"/>

<img src="prints/ex4-3.png" width="100%"/>

</details>

### 🏭 Manutenção preditiva

<img src="prints/ex5-1.png" width="100%"/>

<details>
<summary>Ver mais 4 página(s)</summary>

<img src="prints/ex5-2.png" width="100%"/>

<img src="prints/ex5-3.png" width="100%"/>

<img src="prints/ex5-4.png" width="100%"/>

<img src="prints/ex5-5.png" width="100%"/>

</details>

### ⏱️ Previsão de atrasos nas entregas

<img src="prints/ex6-1.png" width="100%"/>

<details>
<summary>Ver mais 2 página(s)</summary>

<img src="prints/ex6-2.png" width="100%"/>

<img src="prints/ex6-3.png" width="100%"/>

</details>

## 🎨 Layouts propostos pelo curso

<details>
<summary>Ver os layouts de cada exercício</summary>

| Pedidos | Supply chain | RH |
|---|---|---|
| <img src="exercicio1/Layout%20Pedidos/Slide1.PNG" width="260"/> | <img src="exercicio2/Layout%20SupplyChain/Slide1.PNG" width="260"/> | <img src="exercicio3/Layout/Layout%20RH/Slide1.PNG" width="260"/> |

| Marketing | Manutenção preditiva | Entregas |
|---|---|---|
| <img src="exercicio4/layout/Layout%20MKT%20IA/Slide1.PNG" width="260"/> | <img src="exercicio5/layout/Layout%20Manuten%C3%A7ao%20Preditiva/Slide1.PNG" width="260"/> | <img src="exercicio6/layout/Layout%20entregas/Slide1.PNG" width="260"/> |

</details>

## 🧠 O que pratiquei

- Modelagem de dados e **tabela calendário** em DAX (anotações em [`anotacoes-dax.txt`](anotacoes-dax.txt) e [`prompt_calendario`](prompt_calendario)).
- Medidas DAX, inteligência de tempo e KPIs.
- Transformação de dados com Power Query.
- **IA aplicada ao BI**: notebook em Python gerando previsões que o painel consome.

## ▶️ Como abrir

Baixe o repositório e abra os arquivos `.pbix` no **Power BI Desktop** (gratuito). As bases de cada exercício estão na própria pasta.
