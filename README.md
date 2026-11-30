#  KnowledgeX  — Research Knowledge Graph & Discovery Engine

**Day 17 | Daily Data Science Portfolio Challenge**

KnowledgeX AI is an NLP-powered research discovery system that transforms research papers into an interconnected knowledge graph. It analyzes research concepts, identifies relationships between papers, recommends relevant studies, discovers potentially underexplored topics, and evaluates concept influence across a research corpus.

The goal is to make research exploration more structured, explainable, and intelligent.

---

## 🚀 Project Overview

Research papers are growing rapidly, making it difficult to identify connections between studies, understand emerging research areas, and discover potentially unexplored concepts.

KnowledgeX AI addresses this challenge by combining Natural Language Processing, Machine Learning, and Graph Theory to build a connected research intelligence system.

Instead of treating papers as isolated documents, it models them as interconnected knowledge entities.

## ✨ Key Features

### 1. Research Paper Collection
- Retrieves research paper metadata and abstracts using the OpenAlex API.
- Extracts paper titles, publication years, citation counts, and DOI information.
- Includes a fallback demonstration dataset if live data retrieval is unavailable.

### 2. NLP-Based Concept Extraction
- Extracts important research concepts from paper abstracts.
- Uses text preprocessing and keyword-based concept identification.
- Converts research documents into numerical TF-IDF representations.

### 3. Intelligent Paper Recommendations
- Calculates cosine similarity between research papers.
- Identifies related studies based on textual similarity.
- Provides explainable recommendations through shared concepts.

### 4. Research Knowledge Graph
- Builds a heterogeneous graph containing paper nodes and concept nodes.
- Connects papers to the concepts they discuss.
- Creates relationships between papers based on similarity.
- Exports the graph in GraphML format.

### 5. Graph Intelligence
Analyzes the knowledge network using:

- Degree Centrality
- Betweenness Centrality
- PageRank
- Community Detection
- Greedy Modularity Optimization

### 6. Research Gap Discovery
- Identifies less frequently discussed concepts within the collected corpus.
- Evaluates concept connectivity.
- Detects rare concept combinations.
- Generates exploratory research opportunity scores.

### 7. Explainable Research Intelligence
- Explains why two papers are recommended together.
- Identifies shared and unique concepts.
- Calculates corpus-relative novelty scores.
- Measures concept influence using graph metrics.

### 8. Knowledge Visualization
- Research similarity matrix
- Concept frequency analysis
- Knowledge graph visualization
- PageRank analysis
- Research novelty analysis

---

## 🧩 DSA Problem Solved

**Breadth-First Search (BFS) — Shortest Path in an Unweighted Graph**

Real-world application:

Finding the shortest connection between two research concepts through a network of related concepts.

For example:

`AI → Machine Learning → Data Science → Statistics`

**Complexity Analysis:**
- Time Complexity: O(V + E)
- Space Complexity: O(V)

Where:
- V = Number of vertices
- E = Number of edges

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| NLP | TF-IDF, Cosine Similarity |
| Graph Analytics | NetworkX |
| Visualization | Matplotlib, Seaborn |
| Research Data | OpenAlex API |
| Environment | Google Colab |

---

## 📂 Project Structure

```text
KnowledgeX_AI/
│
├── data/
│   └── knowledge_graph.graphml
│
├── models/
│
├── reports/
│   ├── research_papers.csv
│   ├── centrality_analysis.csv
│   ├── research_gap_analysis.csv
│   ├── concept_pair_analysis.csv
│   ├── research_novelty_scores.csv
│   ├── concept_influence_scores.csv
│   ├── cluster_intelligence.csv
│   └── final_evaluation.json
│
├── plots/
│
└── README.md
```

*The exact generated files may vary depending on the execution and available data.*

---

## ▶️ How to Run

1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Run the notebook cells sequentially.
4. Allow the research data collection and analysis modules to execute.
5. Explore the generated visualizations, knowledge graph, recommendations, and reports.

No separate frontend or dashboard is required.

---

## 📊 Expected Outputs

- Research paper dataset
- TF-IDF feature representations
- Paper similarity matrix
- Research paper recommendations
- Heterogeneous knowledge graph
- Graph centrality rankings
- Community detection results
- Research gap analysis
- Concept pair analysis
- Explainable recommendation reports
- Research novelty scores
- Concept influence rankings
- BFS shortest-path results

---

## ⚠️ Limitations

- Concept extraction relies on a predefined keyword vocabulary.
- TF-IDF measures lexical similarity rather than full semantic understanding.
- Research gap scores are exploratory and depend on the collected dataset.
- Novelty scores are relative to the available research corpus and do not establish scientific originality.
- The fallback demonstration dataset must not be interpreted as live research data.

KnowledgeX AI is an exploratory research discovery system, not a replacement for a systematic literature review.

---

## 🎯 Learning Outcomes

Through this project, I explored the practical integration of:

- Natural Language Processing
- Information Retrieval
- Machine Learning
- Knowledge Graph Construction
- Graph Theory
- Network Centrality
- Community Detection
- Explainable Recommendations
- DSA and Graph Traversal Algorithms

---

## 👨‍💻 Author

**Aditya Dhage**

**Project:** KnowledgeX AI  
**Challenge:** Day 17 — Daily Data Science Portfolio Challenge

---

⭐ If you find this project interesting, consider starring the repository!
