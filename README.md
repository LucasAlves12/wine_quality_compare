# Classificação de Qualidade de Vinhos Tintos 🍷

## Descrição do Projeto

Este projeto implementa um sistema de Machine Learning para classificação da qualidade de vinhos tintos com base em suas propriedades físico-químicas. O objetivo é comparar diferentes algoritmos de aprendizado de máquina e avaliar o impacto do balanceamento de classes no desempenho dos modelos.

## Dataset

**Fonte**: [Wine Quality Dataset - Vinho Tinto](https://archive.ics.uci.edu/dataset/186/wine+quality)  
**Arquivo**: `winequality-red.csv`

### Características do Dataset
- **Amostras originais**: 1599 registros
- **Features**: 11 propriedades físico-químicas
- **Target**: Qualidade do vinho (escala de 0-10)

### Atributos
1. Fixed acidity (acidez fixa)
2. Volatile acidity (acidez volátil)
3. Citric acid (ácido cítrico)
4. Residual sugar (açúcar residual) - *removido após análise*
5. Chlorides (cloretos)
6. Free sulfur dioxide (dióxido de enxofre livre)
7. Total sulfur dioxide (dióxido de enxofre total)
8. Density (densidade)
9. pH
10. Sulphates (sulfatos)
11. Alcohol (teor alcoólico)

## Metodologia

### 1. Pré-processamento
- ✅ Remoção de duplicatas
- ✅ Tratamento de valores ausentes
- ✅ Padronização das features (StandardScaler)
- ✅ Transformação do target em classes categóricas:
  - **bad**: qualidade < 5
  - **normal**: qualidade 5-6
  - **good**: qualidade > 6

### 2. Feature Engineering
- Análise de correlação com a variável target
- Remoção da feature `residual sugar` (baixa correlação: ~0.01)
- Visualização da matriz de correlação

### 3. Tratamento do Desbalanceamento
O dataset apresenta desbalanceamento significativo nas classes. Foram testadas três técnicas:
- **Random Undersampling**: redução da classe majoritária
- **Random Oversampling**: replicação da classe minoritária
- **SMOTE** (Synthetic Minority Over-sampling Technique): geração sintética de amostras

**Técnica selecionada**: SMOTE (melhor preservação de informação)

### 4. Modelos Treinados

Seis algoritmos foram treinados e otimizados com Grid Search:

1. **SVM** (Support Vector Machine)
2. **Logistic Regression**
3. **Decision Tree**
4. **Random Forest**
5. **Gradient Boosting**
6. **KNN** (K-Nearest Neighbors)

### 5. Avaliação
Cada modelo foi avaliado em duas condições:
- ✅ **Com balanceamento** (SMOTE)
- ✅ **Sem balanceamento** (dados originais)

**Métricas utilizadas**:
- Acurácia
- Precisão (Precision)
- Recall
- F1-Score

## Estrutura do Projeto

```
trab_final/
│
├── wine_quality.ipynb          # Notebook principal com toda a análise
├── winequality-red.csv         # Dataset original
├── assets/                     # Pasta para recursos adicionais
└── README.md                   # Este arquivo
```

## Resultados Principais

### Comparação de Performance
O projeto demonstra claramente:
- O impacto do balanceamento de classes no desempenho dos modelos
- Diferenças entre algoritmos em datasets desbalanceados
- Trade-offs entre acurácia, precisão e recall

### Visualizações Incluídas
- 📊 Matriz de correlação (heatmap)
- 📊 Distribuição de classes (original vs. balanceada)
- 📊 Comparação de técnicas de balanceamento
- 📊 Acurácia dos modelos (com/sem balanceamento)
- 📊 Tempo de treinamento
- 📊 Métricas comparativas (Acurácia, Precisão, Recall, F1-Score)

## Tecnologias Utilizadas

```python
- Python 3.x
- pandas
- numpy
- scikit-learn
- imbalanced-learn
- matplotlib
- seaborn
```

## Como Executar

1. **Instalar dependências**:
```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn
```

2. **Executar o notebook**:
   - Abra `wine_quality.ipynb` no Jupyter Notebook ou VS Code
   - Execute as células sequencialmente

## Insights do Projeto

### Features Mais Importantes
As features com maior correlação absoluta com a qualidade são identificadas na análise exploratória.

### Impacto do SMOTE
O balanceamento com SMOTE mostrou impacto significativo em:
- Melhoria do recall para classes minoritárias
- Redução de viés para a classe majoritária
- Trade-off entre diferentes métricas

### Melhor Modelo
O melhor modelo é determinado com base no F1-Score, que equilibra precisão e recall, sendo mais adequado para datasets desbalanceados.

## Autor

Projeto desenvolvido como trabalho final da disciplina de Aprendizado de Máquina (2025.2)

## Licença

Este projeto é de código aberto para fins educacionais.

---

**Data de criação**: Dezembro/2025  
**Status**: ✅ Completo
