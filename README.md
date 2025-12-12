# 🩺 MVP – Pipeline de Dados em Nuvem (Doença Cardíaca)

Este repositório contém o MVP desenvolvido para a Pós-Graduação em Engenharia de Dados, implementando um **pipeline de ingestão, transformação e análise** utilizando **Databricks** e a arquitetura **Bronze → Silver → Gold**.

---

## 🚀 Objetivo

Construir um pipeline de dados em nuvem para analisar fatores associados à **doença cardíaca**, respondendo perguntas como:

- Idade influencia no diagnóstico?
- O tipo de dor no peito está relacionado ao risco?
- Colesterol, glicemia e frequência cardíaca impactam no desfecho?
- Existem diferenças importantes entre homens e mulheres?

---

## ☁️ Arquitetura da Solução

**Databricks (Free Edition) + Unity Catalog + Medallion Architecture**

Raw (Volume) → Bronze → Silver → Gold → Análises

- **Bronze:** ingestão bruta do `heart.csv`  
- **Silver:** padronização e limpeza  
- **Gold:** modelo dimensional (dimensões + fato)  
- **Análise:** correlações e insights clínicos  

---

## 🗂️ Estrutura do Repositório

/src
01_bronze_ingestao.py
02_silver_transformacoes.py
03_gold_modelagem.py
04_analise_dados.py

/docs
MVP_Pipeline_Cardiaco.docx

/data
heart.csv


---

## 🧠 Principais Insights

- Idade e MaxHR têm forte relação com o diagnóstico.  
- Dor no peito do tipo **ASY** está altamente associada à doença.  
- Homens apresentam maior prevalência.  
- Glicemia elevada (FastingBS = 1) aumenta a probabilidade de doença.  

---

## 🧪 Como Executar

1. Criar um **Volume** no Databricks  
2. Fazer upload do arquivo `heart.csv`  
3. Criar notebooks e colar os códigos da pasta `/src`  
4. Executar na ordem:

01 → 02 → 03 → 04

---

## 📚 Dataset

- **Nome:** Heart Disease Dataset  
- **Origem:** Kaggle (uso educacional)  
- **Linhas:** 918 | **Colunas:** 12  

---

## 📝 Licença

Dataset de uso público.  
Projeto acadêmico sem fins comerciais.

---

## ✨ Autora

**Alessandra Pereira Cipriano**

