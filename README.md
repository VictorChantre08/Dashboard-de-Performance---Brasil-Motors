# Dashboard de Performance e Análise Estratégica - Brasil Motors 🚗💨

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-CC292B?style=for-the-badge&logo=sqlite&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📝 Sobre o Projeto
Este projeto de Business Intelligence foi desenvolvido para a **Brasil Motors**, uma loja de veículos, com o objetivo de analisar o desempenho comercial do negócio e facilitar a tomada de decisão estratégica.

O foco da solução é transformar dados brutos em insights claros sobre as vendas, avaliando a performance individual dos vendedores, o giro das marcas, a distribuição das vendas pelo país e as preferências de forma de pagamento dos clientes.

> **Aviso:** a Brasil Motors e todos os dados deste projeto (clientes, vendedores, vendas e estoque) são **fictícios**, criados para fins de estudo e portfólio. Qualquer semelhança com pessoas ou empresas reais é coincidência.

## 🗂️ Base de Dados
A base fictícia reúne quatro tabelas, tratadas em Python e disponibilizadas em CSV:

| Tabela | Registros | Arquivo |
| :--- | :---: | :--- |
| Vendas (2015 a 2024) | 300 | `dados_limpos_vendas.csv` |
| Clientes | 40 | `dados_limpos_clientes.csv` |
| Estoque | 80 | `dados_limpos_estoque.csv` |
| Vendedores | 10 | `dados_limpos_vendedores.csv` |

## 🚀 Estrutura e Funcionalidades
O dashboard tem um menu de navegação lateral com três visões principais, para que a análise siga uma narrativa lógica e direta:

*   **Página Inicial (Performance de Vendas):** KPIs de vendas registradas (300, sendo 259 concluídas, 21 canceladas e 20 em andamento), Faturamento Total (R$ 21,9 Mi) e Ticket Médio (R$ 73 mil). Inclui a evolução do faturamento por ano, o ranking por vendedor e a distribuição por forma de pagamento (Financiado 56%, À vista 27%, Consórcio 17%).
*   **Mapa de Vendas (Distribuição Geográfica e Marcas):** Análise espacial dos estados com maior volume de negócios, com o faturamento e o volume de vendas por montadora (Jeep, Toyota, Volkswagen, etc.).
*   **Controle de Estoque (Inventário):** Lucro Potencial (R$ 754 mil), Custo Total de Estoque (R$ 4,5 Mi) e proporção de carros novos e usados (80 veículos no pátio), além de uma tabela para auditar cada unidade.

## 🛠 Tecnologias e Técnicas Aplicadas
*   **Power BI:** Visual, modelagem de dados e métricas em DAX. Navegação por botões (Bookmarks/Ações) para uma interface no estilo de aplicativo.
*   **Python (pandas):** Tratamento e limpeza dos dados. O script `brasil_motors.py` lê as abas da planilha de origem (vendedores, clientes, estoque e vendas), padroniza os nomes das colunas e exporta um CSV por tabela.
*   **SQL:** Estruturação e consulta da base para alimentar as tabelas do dashboard.
*   **Design de UI/UX:** Paleta de cores corporativa, alinhamento consistente, agrupamento visual e ícones minimalistas para facilitar a leitura.

## 📊 Visualização do Dashboard
Capturas de tela da interface final:

| Visão de Vendedores | Mapa e Marcas | Controle de Estoque |
| :---: | :---: | :---: |
| ![Tela Principal](Tela%20Principal.png) | ![Mapa de Vendas](MapaVendas.png) | ![Controle de Estoque](Estoque.png) |

---
*Transformando dados automotivos em inteligência de negócios.*
