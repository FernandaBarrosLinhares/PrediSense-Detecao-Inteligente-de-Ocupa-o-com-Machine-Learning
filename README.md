# PrediSense – Detecção Inteligente de Ocupação com Machine Learning

Desenvolvimento de um pipeline de Machine Learning para identificar ambientes ocupados ou desocupados a partir de dados de sensores IoT, utilizando algoritmos de classificação KNN e Árvore de Decisão, com foco em automação predial e eficiência energética.

## Problema
Um complexo industrial com sensores IoT precisa identificar se salas e escritórios estão ocupados (`1`) ou desocupados (`0`), para apoiar o desligamento de ar-condicionado e iluminação e reduzir custos com energia. Este projeto é um notebook de análise e modelagem e não aciona equipamentos.

## Base de dados
Occupancy Detection Dataset (UCI), em um único arquivo com 20.560 registros: `data/raw/occupancy_completo.csv`.
Variáveis: `Temperature`, `Humidity`, `Light`, `CO2`, `HumidityRatio` e o alvo `Occupancy`. A coluna `date` não é usada na modelagem.

## Tecnologias
Python, Jupyter Notebook, pandas, Matplotlib, Seaborn, scikit-learn, Git e GitHub.

## Planejamento inicial
1. **Preparação do ambiente:** criar o `venv` e organizar as pastas.
2. **Importação dos dados:** importar o arquivo CSV.
3. **Leitura e verificação:** usar `info()`, `describe()` e `shape`.
4. **Limpeza:** tratar duplicados, nulos e outliers.
5. **Análise exploratória:** criar no mínimo 3 gráficos.
6. **Feature Engineering:** criar uma nova variável numérica.
7. **Separação das variáveis:** `X` (preditoras) e `y` (alvo).
8. **Divisão dos dados:** 80% para treino e 20% para teste.
9. **Escalonamento:** `StandardScaler` somente no KNN, com `fit_transform` no treino e `transform` no teste.
10. **Modelagem:** treinar e testar KNN e Árvore de Decisão.
11. **Ajuste de hiperparâmetros:** ajustar os dois modelos e comparar as acurácias.
12. **Análise de overfitting:** comparar as acurácias de treino e teste. Treino muito acima do teste indica overfitting.
13. **Escolha do modelo:** escolher com base nos dados de teste.

> No notebook, a análise exploratória foi feita antes da limpeza, seguindo as fases do documento do projeto.

## Implementação
- **Limpeza:** não houve duplicados nem nulos. Os outliers foram analisados com boxplot e IQR e mantidos.
- **Nova variável:** `indice_calor_umidade = Temperature * Humidity`.
- **Divisão:** 80/20, com `stratify=y` e `random_state=42`.
- **Escalonamento:** `StandardScaler` somente no KNN.
- **Modelos:** KNN (K = 3, 5 e 7) e Árvore de Decisão (`max_depth` = 3, 5 e sem limite).

## Resultados

| Melhor configuração | Acurácia no teste |
|---|---|
| KNN (K=3) | 99,27% |
| Árvore de Decisão (profundidade 3) | 98,83% |

O modelo escolhido foi o **KNN com K=3**. A diferença para a Árvore é pequena. A Árvore sem limite apresentou sinal de overfitting leve (100% no treino e 98,78% no teste).

## Estrutura
```
├── data/raw/occupancy_completo.csv
├── notebooks/predisense.ipynb
├── requirements.txt
└── README.md
```

## Como executar
No Windows, com Git Bash e Python instalado:
```bash
git clone https://github.com/FernandaBarrosLinhares/PrediSense-Detec-o-Inteligente-de-Ocupa-o-com-Machine-Learning.git
cd PrediSense-Detec-o-Inteligente-de-Ocupa-o-com-Machine-Learning
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
```
Abra `notebooks/predisense.ipynb` no VS Code (com as extensões Python e Jupyter), selecione o kernel do `.venv` e clique em **Run All**.

## Limitações e melhorias
- Os hiperparâmetros foram comparados no conjunto de teste, e leituras próximas no tempo podem estar no treino e no teste. A acurácia pode estar otimista.
- Usar validação cruzada adequada à ordem temporal.
- Avaliar o modelo em um período separado.
- Analisar precisão, recall e matriz de confusão, pois as classes são desbalanceadas.

## Autora
Fernanda Barros Linhares