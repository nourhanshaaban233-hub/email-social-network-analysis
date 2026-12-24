# How the email network is analysed

This guide shows how a list of emails becomes a map of who holds the network together. There is no code here, only diagrams and tables.

[Back to the project](README.md)

---

## 1. Architecture

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S0["<b>Input</b><br/>Pairs: sender<br/>and receiver"]
    S1["<b>Build</b><br/>Addresses are points<br/>emails are arrows"]
    S2["<b>Simplify</b><br/>Repeats and<br/>self-links out"]
    S3["<b>Measure</b><br/>Links, bridges<br/>groups"]
    S4["<b>Output</b><br/>Hubs, groups<br/>and maps"]
    S0 --> S1 --> S2 --> S3 --> S4
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S0 k0
    classDef k1 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class S2 k1
    classDef k2 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class S1 k2
    classDef k3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class S3 k3
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class S4 k4
```

## 2. Steps

| Step | Input | What happens | Rule | Output |
|---|---|---|---|---|
| **1. Load** | Text file with two columns | Each row is one sender and one receiver | - | Table of pairs |
| **2. Build the network** | Table of pairs | Every address becomes a point, every pair an arrow | The direction is kept | 265,214 points, 420,045 arrows |
| **3. Simplify** | Network | Repeated arrows and arrows to the same address are removed | After that, only addresses with more than 1 link stay | Smaller network |
| **4. Measure each address** | Network | Three scores for every address | See the next table | Ranking |
| **5. Find the hubs** | Scores | Two limits are used together | More than 100 links **and** a bridge score over 500 | List of hubs |
| **6. Find groups** | Network | The Louvain method joins addresses that write to each other often | Stop when the groups do not get better | Colour for each group |
| **7. Describe the whole** | Network | Density, triangles, two-way links and hub pattern | - | Table of results |

## 3. What each measure means

| Measure | Question | How to read it |
|---|---|---|
| Degree | How many contacts? | High = a hub |
| Betweenness | How often is this address on the shortest way between two others? | High = a bridge between groups |
| Closeness | How near is everybody else? | High = news arrives fast |
| Density | How many of all possible links exist? | Near 0 = very empty network |
| Transitivity | Do two contacts of one person know each other? | 0.004 = almost never |
| Reciprocity | Do people answer? | Share of two-way links |
| Assortativity | Do hubs link to hubs? | −0.21 = hubs link mostly to small addresses |

## 4. How a hub is found

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart TB
    A["<b>One address</b><br/>"]
    B["<b>More than 100 links?</b><br/>"]
    C["<b>Bridge score over 500?</b><br/>"]
    N["<b>Not a hub</b><br/>"]
    H["<b>Hub</b><br/>"]
    A --> B
    B -->|No| N
    B -->|Yes| C
    C -->|No| N
    C -->|Yes| H
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A k0
    classDef k1 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class N k1
    classDef k3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class B,C k3
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class H k4
```

## 5. Libraries and functions

| Library | Functions | Used here for |
|---|---|---|
| pandas | `read_csv` `sample` | Load the pairs and take a sample for the maps |
| igraph | `Graph.TupleList` `simplify` | Build and simplify the network |
| igraph | `degree` `betweenness` `closeness` | Scores of each address |
| igraph | `community_multilevel` | Find groups (Louvain) |
| igraph | `density` `reciprocity` `transitivity_undirected` `assortativity_degree` | Describe the whole network |
| igraph | `layout` `plot` | Draw the maps |
| matplotlib | `hist` `show` | Draw the number of links |

## 6. Limits

- The data has no dates and no content, only who wrote to whom.
- A full map of 265,214 addresses cannot be read, so the maps show a part of the network.
- The two limits for a hub (100 and 500) were chosen by looking at the data. Another network needs other limits.

---

[Back to the project](README.md)
