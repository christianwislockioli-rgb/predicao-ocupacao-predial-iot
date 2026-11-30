# Predição de Ocupação Predial com Sensores IoT

Pipeline de Ciência de Dados desenvolvido em Python para prever a ocupação de salas técnicas e escritórios operacionais a partir de leituras de sensores ambientais IoT. O objetivo é apoiar a automação predial na Indústria 4.0, acionando ou desligando sistemas de climatização (HVAC) e iluminação de forma inteligente para reduzir desperdícios de energia.

---

## Apresentação do Projeto

* **Vídeo :** [Assistir ao Vídeo](https://drive.google.com/file/d/1-r7TxJtRD_CJDxoIfbjMZroItv4b-4mj/view?usp=sharing)
* **Autor:** Christian Lorenzo Oliveira Wislocki

---

## O Problema e a Base de Dados

Em complexos industriais e corporativos, manter ar-condicionado e luzes ligados em salas vazias gera alto custo operacional, enquanto desligá-los por engano em salas ocupadas prejudica o conforto e a produtividade das equipes.

Para resolver esse problema como uma tarefa de classificação binária (`0 = Desocupado`, `1 = Ocupado`), utilizei a base **Occupancy Detection Dataset** (UCI Machine Learning Repository / Kaggle), contendo inicialmente **20.560 registros** de sensores ambientais:

| Variável | Descrição | Unidade |
| :--- | :--- | :--- |
| `Temperature` | Temperatura ambiente | °C |
| `Humidity` | Umidade relativa do ar | % |
| `Light` | Nível de luminosidade | Lux |
| `CO2` | Concentração de dióxido de carbono | ppm |
| `HumidityRatio` | Razão de umidade específica derivada de temperatura e umidade | kg água / kg ar seco |
| `Occupancy` | **Variável alvo** (`0` = Sala vazia, `1` = Sala ocupada) | Binária |

---

## Arquitetura e Etapas do Pipeline

O desenvolvimento foi estruturado em 7 fases sequenciais no notebook `pipeline_ocupacao.ipynb`, seguindo boas práticas para evitar vazamento de dados (*Data Leakage*):

```text
[Dados Brutos: 20.560 linhas]
       │
       ▼
1. EDA ──► Descarte de 'date', análise estatística (Skew/Kurtosis/CV) e correlações
       │
       ▼
2. Data Prep ──► Remoção de 1.441 duplicatas (19.119 linhas) + análise de outliers (IQR)
       │
       ▼
3. Feature Engineering ──► Criação da variável 'razao_co2_luz = CO2 / (Light + 1)'
       │
       ▼
4. Split 80/20 ──► Divisão estratificada (15.295 treino / 3.824 teste, random_state=42)
       │
       ▼
5. Escalonamento ──► StandardScaler (fit_transform no treino / transform no teste) apenas para KNN
       │
       ▼
6. Ajuste de Hiperparâmetros ──► Grid manual de K (KNN) e max_depth (Árvore de Decisão)
       │
       ▼
7. Avaliação Final ──► Comparação no conjunto de teste e escolha do modelo para produção
```

### Principais Decisões Técnicas

* **Tratamento de Duplicatas e Outliers:** Após remover o carimbo de tempo (`date`), 1.441 registros consecutivos idênticos foram eliminados para evitar viés na avaliação. Os valores discrepantes identificados nos boxplots de `CO2` (6,78%), `Temperature` (2,08%) e `Light` (0,04%) foram mantidos por representarem picos reais de ocupação ou incidência solar, não falhas de sensor.
* **Engenharia de Atributos (`razao_co2_luz`):** Criada para capturar a relação conjunta entre iluminação e concentração de gás carbônico. Quando a sala está vazia (`Light = 0`), a razão reflete o nível basal de CO2 (mediana `477,12`); com a sala ocupada e luzes acesas, a mediana cai para `1,97`.
* **Prevenção de Data Leakage:** O `StandardScaler` foi ajustado exclusivamente nos dados de treino após o `train_test_split(..., stratify=y)` e aplicado apenas ao **KNN** (sensível à escala das distâncias), mantendo os dados originais para a **Árvore de Decisão**.

---

## Resultados Obtidos (Conjunto de Teste)

Na avaliação final sobre os **3.824 registros inéditos** de teste (`2.875` desocupados e `949` ocupados), os melhores modelos configurados na Fase 6 apresentaram o seguinte desempenho:

| Modelo | Acurácia no Teste | Precision (Ocupado) | Recall (Ocupado) | F1-Score (Ocupado) | Falsos Negativos | Falsos Positivos |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **KNN (`n_neighbors=5`)** | **99,48%** | **98,64%** | **99,26%** | **98,95%** | **7** | **13** |
| **Árvore de Decisão (`max_depth=8`)** | 99,08% | 97,31% | 99,05% | 98,17% | 9 | 26 |

**Veredito:** O **KNN (K=5)** foi selecionado para o sistema de automação predial por superar a Árvore de Decisão em **0,39 p.p.** de acurácia global, reduzir pela metade os acionamentos desnecessários de HVAC/luz (13 vs. 26 Falsos Positivos) e minimizar o risco de desligamento indevido com pessoas na sala (7 vs. 9 Falsos Negativos).

---

## Tecnologias Utilizadas

* **Linguagem e Ambiente:** Python 3, Jupyter Notebook (`ipykernel 7.4.0`)
* **Manipulação e Análise de Dados:** Pandas (`3.1.1`), NumPy (`2.4.6`), SciPy (`1.17.1`)
* **Visualização de Dados:** Matplotlib (`3.11.2`), Seaborn (`0.13.2`)
* **Machine Learning:** Scikit-Learn (`1.9.1` — `train_test_split`, `StandardScaler`, `KNeighborsClassifier`, `DecisionTreeClassifier`, `accuracy_score`, `classification_report`, `confusion_matrix`)
* **Versionamento:** Git e GitHub (fluxo com branches `main`, `develop`, `feat/*`, `fix/*` e `docs/*`)

---

## Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/christianwislockioli-rgb/predicao-ocupacao-predial-iot.git](https://github.com/christianwislockioli-rgb/predicao-ocupacao-predial-iot.git)
   cd predicao-ocupacao-predial-iot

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
   * Garanta que o arquivo `occupancy_completo.csv` esteja dentro da pasta `data/` na raiz do projeto (`data/occupancy_completo.csv`).
   * Abra o arquivo `pipeline_ocupacao.ipynb` no VS Code ou Jupyter Notebook e execute todas as células sequencialmente (`Run All`).

---

## Estrutura do Repositório

```text
├── data/
│   └── occupancy_completo.csv      # Base histórica de sensores IoT
├── pipeline_ocupacao.ipynb         # Notebook principal com as 7 fases documentadas
├── requirements.txt                # Dependências do ambiente Python
└── README.md                       # Documentação do projeto
```

---

## Melhorias Futuras

* **Validação Cruzada Temporal / K-Fold:** Aplicar `StratifiedKFold` na Fase 6 para validar a estabilidade dos hiperparâmetros em múltiplas partições antes da avaliação final.
* **Engenharia de Atributos Temporais:** Explorar variáveis cíclicas de horário e dia da semana a partir da coluna `date` (como horário comercial vs. madrugada e dias úteis vs. fins de semana).
* **Otimização de Inferência em Borda (Edge IoT):** Serializar o `StandardScaler` e o modelo treinado (`joblib`) e testar algoritmos leves como *Random Forest* ou *LightGBM* para comparação de latência em microcontroladores.