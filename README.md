# 🤖 Projetos de Machine Learning

Dois projetos de Machine Learning em Python, com dados fictícios, feitos para estudar modelos preditivos, explicabilidade e otimização.

| Projeto | Arquivo | Técnicas |
|---|---|---|
| Aprovação de crédito com IA explicável | `credito_ml_lime.ipynb` | Random Forest · LIME |
| Otimização de rotas de entrega | `rotas_kmeans_astar.py` | K-Means · Algoritmo A* |

---

## 1. 💳 Aprovação de crédito com IA explicável

Modelo que simula a aprovação de crédito de clientes e **explica cada decisão**, algo essencial em aplicações financeiras.

**Como funciona**

1. **Dados:** base fictícia de 20 clientes com idade, salário, valor solicitado, tempo de emprego e histórico de crédito. A variável alvo é *Aprovado (Sim/Não)*.
2. **Pré-processamento:** remoção de colunas sem valor preditivo (nome), codificação de variáveis categóricas com `LabelEncoder` e divisão em treino e teste.
3. **Modelo:** `RandomForestClassifier` com 100 árvores.
4. **Explicabilidade:** o `LimeTabularExplainer` mostra quais atributos mais pesaram em cada previsão, no notebook, em texto (`exp.as_list()`) e exportado em HTML.

**Tecnologias:** Python · Pandas · scikit-learn · LIME · Jupyter Notebook

---

## 2. 🚚 Otimização de rotas de entrega

Divide entregas entre entregadores e calcula o melhor caminho dentro de cada grupo.

**Como funciona**

1. **Clustering:** o K-Means agrupa os pontos de entrega em *k* clusters, um por entregador, e os centróides indicam o centro de cada região.
2. **Grafo:** os pontos de um cluster viram nós de um grafo, ligados por arestas com peso igual à distância euclidiana.
3. **Busca A\*:** o algoritmo A\* encontra o caminho de menor custo entre dois pontos do cluster, usando a distância euclidiana como heurística.

**Melhorias possíveis:** resolver a rota que passa por todos os pontos (problema do caixeiro-viajante) e desenhar a rota no gráfico.

**Tecnologias:** Python · NumPy · scikit-learn · Matplotlib · heapq

---

## ▶️ Como rodar

```bash
pip install pandas numpy scikit-learn lime matplotlib jupyter
jupyter notebook credito_ml_lime.ipynb
python rotas_kmeans_astar.py
```

## 👤 Autor

**Winicius César** · [LinkedIn](https://www.linkedin.com/in/winicius-cesar) · [Portfólio](https://portfoliowinicius.vercel.app)
