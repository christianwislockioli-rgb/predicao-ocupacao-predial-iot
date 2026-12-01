# Predição de Ocupação Predial com Sensores IoT

Projeto de Ciência de Dados em Python para prever a ocupação de salas e escritórios a partir de sensores ambientais IoT. A ideia é apoiar a automação predial para controlar ar-condicionado (HVAC) e iluminação conforme a presença de pessoas, evitando gasto desnecessário de energia.

---

## Apresentação do Projeto

* **Vídeo:** [Assistir ao Vídeo](https://drive.google.com/file/d/1-r7TxJtRD_CJDxoIfbjMZroItv4b-4mj/view?usp=sharing)
* **Autor:** Christian Lorenzo Oliveira Wislocki

---

## O Problema e a Base de Dados

Manter luzes e climatização ligadas em salas vazias aumenta o custo operacional, enquanto desligar tudo com pessoas trabalhando prejudica o conforto da equipe.

Para modelar isso como um problema de classificação binária (`0 = Desocupado`, `1 = Ocupado`), utilizei a base **Occupancy Detection Dataset** (UCI / Kaggle), com **20.560 registros** iniciais:

| Variável | Descrição | Unidade |
| :--- | :--- | :--- |
| `Temperature` | Temperatura ambiente | °C |
| `Humidity` | Umidade relativa do ar | % |
| `Light` | Nível de luminosidade | Lux |
| `CO2` | Concentração de dióxido de carbono | ppm |
| `HumidityRatio` | Razão de umidade específica (derivada de temperatura e umidade) | kg água / kg ar seco |
| `Occupancy` | **Variável alvo** (`0` = Sala vazia, `1` = Sala ocupada) | Binária |

---

## Etapas do Pipeline

O notebook `pipeline_ocupacao.ipynb` está dividido em 7 etapas:

1. **EDA:** Descarte da coluna `date`, análise estatística (`mean`, `std`, `CV`, `Skew`, `Kurtosis`) e matriz de correlação.
2. **Data Prep:** Remoção de 1.441 linhas duplicadas (restando 19.119 registros) e análise de outliers via IQR.
3. **Feature Engineering:** Criação da variável `razao_co2_luz = CO2 / (Light + 1)`.
4. **Split 80/20:** Divisão estratificada (`15.295` treino / `3.824` teste, `random_state=42`).
5. **Escalonamento:** `StandardScaler` ajustado apenas no treino (`fit_transform`) e aplicado no teste (`transform`) para o KNN.
6. **Ajuste de Hiperparâmetros:** Testes manuais variando `K` no KNN e `max_depth` na Árvore de Decisão para controlar overfitting.
7. **Avaliação Final:** Comparação no conjunto de teste usando acurácia, precision, recall, F1-score e matriz de confusão.

### Principais Decisões Técnicas

* **Duplicatas e Outliers:** Sem a coluna `date`, 1.441 leituras consecutivas ficaram idênticas e foram removidas. Os outliers de `CO2` (6,78%), `Temperature` (2,08%) e `Light` (0,04%) foram mantidos porque representam picos reais de ocupação ou incidência solar, não erro de sensor.
* **Nova Feature (`razao_co2_luz`):** Ajuda a diferenciar sala vazia (mediana `477,12`) de sala ocupada (mediana `1,97`), mesmo nos momentos em que as pessoas saíram mas o nível de CO2 ainda está caindo.
* **Prevenção de Data Leakage:** O `StandardScaler` foi aplicado depois do `train_test_split` e apenas para o **KNN**, mantendo os dados originais para a **Árvore de Decisão**.

---

## Resultados Obtidos (Conjunto de Teste)

Avaliação nos **3.824 registros** de teste (`2.875` desocupados e `949` ocupados):

| Modelo | Acurácia no Teste | Precision (Ocupado) | Recall (Ocupado) | F1-Score (Ocupado) | Falsos Negativos | Falsos Positivos |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **KNN (`n_neighbors=5`)** | **99,48%** | **98,64%** | **99,26%** | **98,95%** | **7** | **13** |
| **Árvore de Decisão (`max_depth=8`)** | 99,08% | 97,31% | 99,05% | 98,17% | 9 | 26 |

**Escolha do Modelo:** O **KNN (K=5)** foi escolhido por atingir **99,48%** de acurácia, reduzir pela metade os acionamentos desnecessários de energia (13 vs. 26 falsos positivos) e errar menos vezes desligando o sistema com gente na sala (7 vs. 9 falsos negativos).

---

## Tecnologias Utilizadas

* **Linguagem e Ambiente:** Python 3, Jupyter Notebook
* **Análise e Visualização:** Pandas, NumPy, Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (`train_test_split`, `StandardScaler`, `KNeighborsClassifier`, `DecisionTreeClassifier`, métricas de classificação)
* **Versionamento:** Git e GitHub

---

## Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/christianwislockioli-rgb/predicao-ocupacao-predial-iot.git](https://github.com/christianwislockioli-rgb/predicao-ocupacao-predial-iot.git)
   cd predicao-ocupacao-predial-iot
   ```

2. **Crie e ative um ambiente virtual:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # Linux/macOS:
   source venv/bin/activate
   ```

3. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Execute o notebook:**
   * Verifique se o arquivo `occupancy_completo.csv` está dentro da pasta `data/` (`data/occupancy_completo.csv`).
   * Abra `pipeline_ocupacao.ipynb` no VS Code ou Jupyter Notebook e execute todas as células (`Run All`).

---

## Estrutura do Repositório

```text
├── data/
│   └── occupancy_completo.csv      # Base histórica de sensores IoT
├── pipeline_ocupacao.ipynb         # Notebook principal com as 7 fases
├── requirements.txt                # Dependências do projeto
└── README.md                       # Documentação
```

---

## Melhorias Futuras

* **Validação Cruzada:** Usar `StratifiedKFold` na Fase 6 para testar a estabilidade dos hiperparâmetros em várias divisões da base.
* **Uso da Coluna `date`:** Extrair hora do dia e dia da semana para diferenciar horário comercial de madrugadas e fins de semana.
* **Testes com Outros Modelos:** Avaliar algoritmos como Random Forest ou Gradient Boosting e salvar o pipeline treinado com `joblib`.