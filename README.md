# ClearBank - Análise Financeira com Python

## 📋 Descrição

Sistema de análise financeira que lê, valida e processa transações bancárias de um arquivo CSV, gerando relatórios formatados e exportando dados em JSON.

## 🎯 Funcionalidades Implementadas

✅ Leitura e validação de arquivos CSV com módulo nativo  
✅ Tratamento robusto de erros (try/except)  
✅ Cálculo de métricas financeiras mensais  
✅ Identificação de transações suspeitas (> R$ 10.000)  
✅ Exportação de relatório estruturado em JSON  
✅ Exibição formatada no terminal com valores em R$  

## 📊 Métricas Calculadas

Para cada mês:
- Quantidade de transações
- Total de créditos
- Total de débitos
- Saldo mensal (crédito - débito)
- Valor médio por transação
- Maior e menor valor

## 🚀 Como Executar

### No Google Colab (Recomendado)
1. Abra `desafio-final.ipynb` no Colab
2. Execute todas as células em ordem

### No Jupyter Local
1. Coloque `transacoes.csv` na mesma pasta do notebook
2. Execute o notebook normalmente (Python 3.10+)

## 📁 Estrutura
clearbank-analise/
├── desafio-final.ipynb    # Notebook principal
├── relatorio.json         # Saída gerada automaticamente
└── README.md              # Este arquivo

## 📤 Saídas Geradas

- **Terminal:** Relatório com todas as métricas mensais
- **relatorio.json:** Dados estruturados com resumo mensal e transações suspeitas

## 🔒 Requisitos Técnicos

- Python 3.10+
- Módulos nativos apenas (csv, json, datetime, collections)
- Sem dependências externas

## 📈 Resultados da Execução

- Total de linhas lidas: 20
- Linhas válidas: 14
- Linhas inválidas: 6
- Período analisado: 6 meses
- Transações suspeitas identificadas: 3

---

**Status:** ✅ Desafio Concluído
