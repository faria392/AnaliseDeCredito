# Análise de Risco de Crédito: inadimplência em cartões de crédito

Projeto de análise e ciência de dados para entender **quem tem mais chance de dar calote no cartão de crédito** e como um banco poderia usar isso na hora de aprovar crédito.

Fiz a análise em duas partes: primeiro respondi perguntas de negócio com **SQL** e depois treinei um **modelo de Machine Learning** para prever a inadimplência e simular uma política de aprovação.

## O problema

Pensei no projeto do ponto de vista de um gerente de risco de crédito, que precisa decidir:

- quem aprovar;
- quanto de limite dar;
- onde focar a cobrança.

A partir disso, defini 5 perguntas:

1. Qual o tamanho do problema (taxa de inadimplência e dinheiro em risco)?
2. Quais faixas de limite e de idade têm risco acima da média?
3. Quem já está atrasando tem quantas vezes mais risco?
4. Clientes que usam quase todo o limite são mais arriscados?
5. Onde está concentrado o dinheiro em risco?

## Dados

[Default of Credit Card Clients](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients), do UCI Machine Learning Repository.

- 30.000 clientes de um banco em Taiwan
- Período de abril a setembro de 2005
- Limite, dados demográficos, situação de pagamento, valor das faturas e dos pagamentos de cada mês
- Alvo: se o cliente deu calote no mês seguinte
- Valores em dólares taiwaneses (NT$)

## Principais resultados

- **Tamanho:** 22,1% dos clientes deram calote no mês seguinte, com cerca de NT$ 322 milhões em faturas de clientes inadimplentes.
- **Perfil:** o risco cai de forma contínua com o limite, de 31,8% na faixa mais baixa para 13,8% na mais alta. A idade faz pouca diferença.
- **Sinal de alerta:** quem estava com 2 ou mais meses de atraso em setembro tem **5 vezes mais risco** do que quem estava em dia (69,6% contra 13,8%).
- **Dinheiro em risco:** a faixa de limite mais alto tem a menor taxa de calote, mas concentra a maior parte do dinheiro em risco (25,4%).
- **Modelo:** o LightGBM chegou a AUC de **0,776**, contra 0,746 da regressão logística.
- **Política de crédito:** aprovando cerca de 79% dos clientes, a inadimplência entre os aprovados cairia de 22,1% para 13,2%, barrando 53% dos calotes.

**Recomendação:** o atraso recente deveria virar uma regra de alerta imediata, já que quase 7 em cada 10 clientes com 2+ meses de atraso dão calote. Na cobrança, o banco não deveria olhar só a taxa, porque o dinheiro em risco está mais nos clientes de limite alto.

## Como fiz

**1. Preparação dos dados**
- Renomeei as colunas (vêm como `X1` a `X23`) para nomes em português.
- Tratei códigos que aparecem nos dados mas não estão na documentação (escolaridade 0/5/6, estado civil 0 e status -2/0).
- Criei novas variáveis: pior atraso no semestre, uso do limite, faixas de idade e de limite.
- Salvei a base tratada num banco SQLite.

**2. Análise em SQL**
- Uma consulta para cada pergunta de negócio, sempre comparando com a média da carteira.
- Usei `CASE WHEN`, subconsultas, `WITH` (CTE) e `UNION ALL`.
- Cada gráfico tem a conclusão no próprio título.

**3. Modelo**
- Regressão logística como baseline e LightGBM.
- Avaliei com AUC e recall, porque a base é desbalanceada (cerca de 1 calote para cada 4 bons pagadores).
- **Não usei a variável `sexo`** no modelo, porque usar sexo para decidir quem recebe crédito pode ser discriminatório.
- Usei SHAP para ver quais variáveis mais pesam na previsão.

**4. Simulação de política**
- Testei diferentes pontos de corte da probabilidade prevista para mostrar o trade-off entre aprovar mais clientes e ter menos inadimplência.

## Tecnologias

Python · pandas · SQLite · matplotlib · scikit-learn · LightGBM · SHAP

## Como rodar

1. Abra o notebook `analise_risco_credito.ipynb` no Google Colab ou no Jupyter.
2. Rode todas as células em ordem. O próprio notebook instala as bibliotecas e baixa os dados da UCI.

Para rodar localmente:

```bash
pip install pandas matplotlib scikit-learn lightgbm shap ucimlrepo
```

## Estrutura

```
AnaliseDeCredito/
├── analise_risco_credito.ipynb   # notebook com a análise completa
└── README.md
```

## Limitações

- Os dados são de 2005 e de um único banco em Taiwan, então os padrões podem não valer para outros contextos.
- Alguns códigos não documentados foram agrupados por premissa.
- O valor em risco é uma aproximação pela fatura de setembro, porque o dataset não traz o valor exato do calote.

## Próximos passos

- Ajustar os hiperparâmetros com validação cruzada.
- Definir o ponto de corte usando custo real (lucro de um bom cliente × prejuízo de um calote).
- Montar um dashboard com os principais resultados.

## Contato

**Gustavo Faria** · Estudante de Ciência de Dados na PUC-Campinas

[LinkedIn](COLOQUE-SEU-LINK) · [GitHub](https://github.com/faria392)
