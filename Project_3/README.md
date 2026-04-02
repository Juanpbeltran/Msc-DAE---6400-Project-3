
# Keyword Network Analysis Project


This project performs a Keyword Network Analysis and Word Frequency Analysis using Python. It extracts keywords from a dataset of articles, builds a co-occurrence network (weighted adjacency matrix), and analyzes the relationships between keywords using graph theory metrics such as degree and strength. The analysis concludes with a visualization of the relationship between these two metrics.

### Data we use:
The project uses a dataset stored in keywords_data.csv. 
- **Format:** CSV (Comma Separated Values).
- **Structure:** Each row represents a different article.
- **Content:** The file contains an article "Title" and several columns of "Keywords" associated with each article.

### To run this analysis, follow these steps:

1. **Prerequisites:** Ensure you have Python installed along with the following libraries:
   - `pandas`
   - `networkx`
   - `matplotlib`
2. **Environment:** Open the Project 3.ipynb file in a Jupyter Notebook environment (like VS Code, JupyterLab, or Google Colab).
3. **Execution:** 
   - Ensure the `keywords_data.csv` file is located in the data folder relative to the notebook.
   - Run the cells sequentially from Task 1 through Task 7.

### The project produces several outputs:
1. **Co-occurrence Matrix:** A symmetric weighted adjacency matrix where cells represent how many times two keywords appeared together in the same article.
2. **Network Statistics:** The total number of unique nodes (keywords) and edges (connections) in the keyword network.
3. **Ranked Lists:** 
   - Top 10 keywords by **Degree** (number of unique connections).
   - Top 10 keywords by **Strength** (sum of all connection weights).
   - Top 10 **Keyword Pairs** that co-occur most frequently.
4. **Visualization:** A scatter plot showing the correlation between Keyword Strength (y-axis) and Degree (x-axis), illustrating the density and weight distribution of the keyword network.