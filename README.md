# 🕸️ Email Network Analysis · Who Talks to Whom?

Social network analysis of a real **European research institution's email network**: 265K people and 420K email links. Find the hubs, the bridges and the communities hidden in who emails whom.

![Python](https://img.shields.io/badge/Python-3.8-3776AB?logo=python&logoColor=white)
![igraph](https://img.shields.io/badge/igraph-Graph%20Analytics-0A7D70)
![Data](https://img.shields.io/badge/Data-SNAP%20Email--EuAll-2C62A0)

---

## The network at a glance

| Metric | Value | What it tells us |
|---|---|---|
| Nodes (email addresses) | **265,214** | |
| Edges (sender → recipient) | **420,045** | |
| Average degree | 3.17 (sd 42.6) | Most people have very few contacts, and a few have thousands |
| Nodes with degree 1 | 207,690 (78%) | A long-tail, **scale-free** structure |
| Density | 5.97 × 10⁻⁶ | Extremely sparse |
| Clustering coefficient | 0.004 | Few closed triangles across the whole graph |
| Degree assortativity | **−0.21** | Hubs mostly connect to low-degree nodes (a hub-and-spoke pattern) |

## Approach

```mermaid
flowchart LR
    A[Email-EuAll edge list<br/>sender → recipient] --> B[Load with pandas<br/>EDA & sampling]
    B --> C[Directed graph<br/>igraph TupleList]
    C --> D[Simplify: remove loops,<br/>duplicates, degree ≤ 1]
    D --> E[Centrality<br/>degree · betweenness · closeness]
    D --> F[Communities<br/>Louvain multilevel]
    D --> G[Structure<br/>density · clustering ·<br/>assortativity · reciprocity]
    E --> H[Influential nodes & hubs<br/>degree > 100 and<br/>high betweenness]
    F --> I[Community visualisation<br/>Kamada–Kawai layout]
```

## Why it matters

The same methods power **organisational network analysis**:
- Finding the people who connect departments (high betweenness).
- Spotting communication silos (communities).
- Measuring how dependent a team is on a few hubs (negative assortativity).

They also carry over directly to knowledge graphs, such as KPI and process graphs in Neo4j.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/email-social-network-analysis.git
cd email-social-network-analysis
pip install -r requirements.txt
jupyter lab notebooks/email_network_analysis.ipynb
```

Data: [Email-EuAll](https://snap.stanford.edu/data/email-EuAll.html) from the Stanford SNAP collection. Save it as `Email-EuAll.txt` next to the notebook. The notebook includes a sampling helper for faster runs.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
