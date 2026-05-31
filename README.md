# 🏦 Detecção de Fraude em Transações Bancárias

## 📋 Descrição do Projeto

Este projeto utiliza técnicas de Machine Learning para detectar fraudes em transações bancárias. O objetivo é desenvolver modelos capazes de identificar transações fraudulentas com alta precisão, minimizando falsos positivos e falsos negativos.

## 🎯 Objetivos

- Desenvolver um modelo de detecção de fraude robusto
- Analisar padrões em transações fraudulentas vs normais
- Implementar técnicas de balanceamento de dados (SMOTE/undersampling)
- Otimizar métricas de Recall (mais importante que Accuracy em fraude)

## 📁 Estrutura do Projeto

```
├── data/
│   ├── raw/           # Dados originais
│   └── processed/     # Dados processados
├── notebooks/         # Jupyter notebooks para análise exploratória
├── src/               # Código fonte do projeto
├── models/            # Modelos treinados salvos
└── README.md          # Este arquivo
```

## 🔧 Metodologia (CRISP-DM)

1. **Entendimento do Negócio**
   - Por que fraudes são difíceis de detectar?
   - Custo de falsos positivos vs falsos negativos

2. **Análise Exploratória (EDA)**
   - Distribuição das transações
   - Valores envolvidos em fraudes vs normais
   - Padrões temporais

3. **Preparação dos Dados**
   - Balanceamento (SMOTE ou undersampling)
   - Feature engineering

4. **Modelo Inicial**
   - Baseline simples (Logistic Regression)
   - Métricas: Accuracy, Precision, Recall, F1-score
   - Por que Recall é mais importante que Accuracy em fraude?

5. **Conclusão & Próximos Passos**
   - O que aprendi?
   - O que faria diferente com mais tempo?

## 🚀 Como Executar

### Instalação de Dependências

```bash
pip install -r requirements.txt
```

### Executar Análise Exploratória

```bash
jupyter notebook notebooks/
```

## 📊 Métricas Importantes

- **Recall**: Capacidade de detectar fraudes reais (mais importante)
- **Precision**: Capacidade de evitar falsos positivos
- **F1-score**: Balance entre Precision e Recall
- **AUC-ROC**: Capacidade geral de discriminação

## 🤝 Contribuindo

Este é um projeto de aprendizado em Machine Learning para detecção de fraudes.

## 📝 Licença

Este projeto é para fins educacionais.
