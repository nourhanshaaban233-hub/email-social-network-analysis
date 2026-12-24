# 🕸️ Email Network Analysis: Who Talks to Whom?

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="480" alt="A few busy hubs hold the whole network together. Illustration of three hubs, each linked to many people who have only one contact. 78% have only one contact. 265,214 email addresses mapped.">
</picture>
</p>

A map of 265,214 email addresses at a European research institution and the 420,045 links between them. It finds the busy hubs, the bridges and the groups.

- **Problem:** In a network this large, nobody can see who holds it together.
- **Approach:** Built the network from sender and receiver pairs, then measured how connected each address is and which groups form.
- **Result:** 78% of the addresses have only one contact. A few hubs link to thousands, mostly to people who have few contacts themselves, so the network depends on those hubs.

**[Open the notebook](notebooks/email_network_analysis.ipynb)** · [Run it yourself](#how-to-run)

*Python, igraph, pandas · Public Email-EuAll data from Stanford SNAP*

---

## Results in detail

| Metric | Value | What it tells us |
|---|---|---|
| Nodes (email addresses) | **265,214** | |
| Edges (sender → recipient) | **420,045** | |
| Average degree | 3.17 (sd 42.6) | Most people have very few contacts, and a few have thousands |
| Nodes with degree 1 | 207,690 (78%) | A long-tail, **scale-free** structure |
| Density | 5.97 × 10⁻⁶ | Extremely sparse |
| Clustering coefficient | 0.004 | Few closed triangles across the whole graph |
| Degree assortativity | **−0.21** | Hubs mostly connect to low-degree nodes (a hub-and-spoke pattern) |

## How it works

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    A[Email-EuAll edge list<br/>sender → recipient] --> B[Load with pandas<br/>EDA & sampling]
    B --> C[Directed graph<br/>igraph TupleList]
    C --> D[Simplify: remove loops,<br/>duplicates, degree ≤ 1]
    D --> E[Centrality<br/>degree · betweenness · closeness]
    D --> F[Communities<br/>Louvain multilevel]
    D --> G[Structure<br/>density · clustering ·<br/>assortativity · reciprocity]
    E --> H[Influential nodes & hubs<br/>degree > 100 and<br/>high betweenness]
    F --> I[Community visualisation<br/>Kamada–Kawai layout]
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A,H c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class B,I c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class C c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class D c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class E c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class F c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class G c6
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

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221) · [More projects](https://github.com/nourhanshaaban233-hub)
