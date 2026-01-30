# World Trade Analysis: Network Science & Economic Complexity
## Project Overview
This project investigates the structural properties of global trade networks using Network Science methodologies. By analyzing a dataset of product classifications (SITC) and node-link relationships, the project aims to identify influential economic actors, detect community clusters, and visualize the complex web of international trade.

## Tech Stack & Skills
- Language: Python
- Libraries: NetworkX, Pandas, NumPy, Matplotlib, Seaborn
- Key Concepts: Graph Theory, Centrality Measures (Degree, Betweenness, Eigenvector), Community Detection (Louvain/Girvan-Newman), Topological Analysis, SITC Product Classification.

## Methodology
- Data Integration: Merged SITC product metadata with node and edge datasets to create a weighted, multi-layered representation of economic interactions.
- Exploratory Network Analysis (ENA): Calculated fundamental graph metrics including density, average path length, and clustering coefficients to determine network robustness.
- Centrality Profiling: Implemented various centrality algorithms to rank products and countries by their "importance" or "influence" within the global market.
- Community Detection: Applied clustering algorithms to uncover hidden "economic blocs" and modules of highly interdependent products.
- Visualization: Developed network maps using force-directed layouts to provide intuitive insights into the connectivity and hierarchy of the trade ecosystem.

## Key Results
- Structural Backbone: Identified a core-periphery structure where a small group of highly connected nodes (products/countries) dominates the majority of network traffic.
- Centrality Correlation: Found a high correlation between Betweenness Centrality and economic complexity, highlighting "bridge" products essential for market diversification.
- Cluster Stability: Revealed distinct product communities that align with industrial sectors, demonstrating the network's ability to mirror real-world economic logic.
- Anomaly Detection: Isolated "orphan" nodes and weakly connected components that represent niche or emerging markets.

## Repository Structure
- Guidi_project.ipynb: Core analysis notebook containing the full implementation of the network pipeline.
- nodes.csv / edges.csv: The primary relational data representing the network's architecture.
- sitc_product.csv: Taxonomy file used for labeling and categorizing nodes within the SITC framework.
