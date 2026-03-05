# Investor-Stock Network Analysis

**Analysis of: Bipartite Networks, Projections, Centrality, and Temporal Evolution**

This repository contains Python code for constructing and analysing investor-stock networks using temporal investment data (Q1 2016–Q2 2023) and stock price data. The analysis covers bipartite networks, projections, filtering, centrality measures, community detection, and correlation networks.

## Analysis Overview

### 1. Bipartite Investor-Stock Network
Built a weighted bipartite graph connecting investors to stocks, where edge weights count the number of quarters each investor held each stock. Visualised using a vertical bipartite layout.

### 2. Network Filtering (Backboning)
Applied noise-corrected backboning to the projected stock-stock network to remove weak connections. Tested thresholds and selected **5.8298** for optimal structure preservation.

### 3. Bipartite vs Unipartite Comparison
Visualised the filtered stock-stock projection (unipartite) using spring layout to highlight stock clustering patterns.

### 4. Quarterly Network Statistics
Generated weighted projections for each quarter and computed AMZN ego networks (radius=1). Key metrics tracked:
- Nodes, edges, density
- Average degree, strength, clustering coefficient
- Degree assortativity

### 5. Temporal Evolution
Plotted time series for nodes, edges, average degree, and density comparing full networks vs AMZN ego networks across quarters.

### 6. Centrality Analysis
Computed **betweenness centrality** on filtered quarterly projections. Identified top 3 most central stocks per quarter and tracked AMZN's centrality over time.

### 7. Community Detection
Applied **Leiden algorithm** to detect communities in filtered quarterly stock networks. Visualised with colour-coded layouts and summarised community sizes.

### 8. Stock Correlation Network
Created a full-period correlation network using monthly returns. Highlighted strong correlations (>0.5) with thick edges and labels.

### 9. Minimum Spanning Trees
- **Full period MST**: Euclidean distance from correlations
- **Temporal MSTs**: Pre-COVID (2018-2020), COVID (2020-2021), Post-COVID (2021-2024)

## Key Visualisations
- Bipartite network layout
- Filtered stock projection
- Quarterly metric time series (4 plots × 2 curves)
- AMZN centrality timeline
- Quarterly community maps
- Correlation network with thresholded edges
- 4 MST visualisations (full + 3 periods)

## Dependencies

pandas, networkx, matplotlib, numpy, backboning, tabulate

**Please note that backboning may need to be downloaded and imported manually**
**Please note that when running the Leiden algorithm implemented, it makes use of a backend called “cograph”, which is based on the Nvidia Cuda architecture (for parallel computing implementations) and will not run on Apple Silicon or AMD hardware. ** 
The cell titled "Clustering and Modularity" will not run on the aforementioned compute units. To run, I recommend using Google Colab's T4 enging


### Data
Please note that **Data is Not included**, but the filestructure is. The data is described but not provided.
The cached results are based on the original data and do not reveal any proprietary information about any parties involved. 

### File Tree

network_sci.ipynb
backboning.py(if manually imported)
Data/
├── Temporal_Data/     # Quarterly .xlsx files (Q1 2016–Q2 2023)
└── Stock_Prices/      # stock_prices.csv (monthly prices)
