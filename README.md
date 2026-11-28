# PrediSense – Detecção Inteligente de Ocupação com Machine Learning

Desenvolvimento de um pipeline de Machine Learning para identificar ambientes ocupados ou desocupados a partir de dados de sensores IoT, utilizando algoritmos de classificação KNN e Árvore de Decisão, com foco em automação predial e eficiência energética.


## Fluxo do projeto

### 1. Preparação do ambiente
- Criar o ambiente virtual (`venv`).
- Organizar as pastas do projeto.

### 2. Importação dos dados
- Importar o arquivo CSV.

### 3. Leitura e verificação
- Ler e inspecionar os dados com `info()` e `describe()`.
- Verificar as dimensões com `shape`.

### 4. Limpeza dos dados
- Tratar duplicados.
- Tratar valores nulos.
- Tratar *outliers*.

### 5. Análise exploratória
- Criar no mínimo 3 gráficos.

### 6. *Feature Engineering*
- Criar uma nova variável numérica.

### 7. Separação das variáveis
- `X`: variáveis preditoras.
- `y`: variável alvo.

### 8. Divisão dos dados
- **80%** para treino.
- **20%** para teste.

### 9. Escalonamento
- Aplicar `StandardScaler` **somente no KNN**.
- Ajustar o escalonador no treino (`fit_transform`) e apenas aplicá-lo no teste (`transform`).

### 10. Modelagem
Treinar e testar dois modelos:
- **KNN** (*K-Nearest Neighbors*)
- **Árvore de Decisão**

### 11. Ajuste de hiperparâmetros
- Ajustar os hiperparâmetros dos dois modelos.
- Comparar as acurácias.

### 12. Análise de *overfitting*
- Comparar as acurácias de treino e teste.
- Uma acurácia de treino muito maior que a de teste indica *overfitting*.

### 13. Escolha do modelo
- Escolher o melhor modelo com base nos dados de teste.


