# TCR Clustering Benchmark Metrics Documentation

This document explains all metrics used in the **TCR clustering benchmark**, including **mathematical definitions** and **worked examples from real data**.

---

## 1. Overview  

The benchmark evaluates clustering algorithms on their ability to group T-cell receptors (TCRs) that recognize the same epitope.  

Two output files are generated:
- **`total.csv`** – overall performance metrics per model  
- **`stats.csv`** – cluster-level statistics  

**Example dataset (Length-based clustering):**
- Total TCRs: 6000  
- Clustered TCRs: 5996 (99.93% retention)  
- Total clusters: 16 (4 small, ≤10 members)  
- Mean cluster size: 374.75  
- Key epitopes:  
  - GILGFVFTL (998 TCRs)  
  - ELAGIGILTV (1000)  
  - RAKFKQLL (1000)  
  - NLVPMVATV (1000)  
  - AVFDRKSDAK (999)  
  - KLGGALQAK (999)  

---

## 2. Global Metrics (from `total.csv`)

### 2.1 Purity
**Definition:** Average fraction of the most frequent epitope in each cluster.  

**Formula:**  
\[
\text{Purity} = \frac{1}{C}\sum_{c=1}^{C} \frac{\max_e n_{c,e}}{n_c}
\]  
where \(n_{c,e}\) = count of epitope \(e\) in cluster \(c\), \(n_c\) = cluster size.  

**Example (Cluster 13):**
- Total TCRs = 1378  
- GILGFVFTL count = 506  
- Purity = 506 / 1378 = **0.368**  

**Overall:** mean across all 16 clusters = **0.321**

---

### 2.2 Purity (Enriched)  
**Definition:** Same as purity, but using the most *enriched* epitope relative to background frequency.  

**Formula:**  
\[
\text{Enrichment}(e,c) = \frac{n_{c,e}/n_c}{N_e/N}
\]  
\[
\text{Purity}_{\text{enriched}} = \frac{1}{C}\sum_{c=1}^C \frac{n_{c,e^*}}{n_c}
\]  
with \(e^*\) = most enriched epitope in cluster \(c\).  

**Example (Cluster 13):**
- GILGFVFTL frequency = 0.368 vs global baseline 0.166  
- Enrichment = 0.368 / 0.166 ≈ 2.21×  
- Most enriched = GILGFVFTL (same as most frequent)  

Result = **0.368**, same as standard purity.

---

### 2.3 Retention  
**Definition:** Proportion of TCRs assigned to clusters.  

**Formula:**  
\[
\text{Retention} = \frac{N_{\text{clustered}}}{N_{\text{total}}}
\]  

**Example:**  
5996 / 6000 = **0.9993**

---

### 2.4 Consistency  
**Definition:** Weighted average proportion of each epitope assigned to its main cluster.  

**Formula:**  
\[
\text{Consistency} = \sum_e \frac{N_{e,\text{main}}}{N_e}\cdot \frac{N_e}{N_{\text{clustered}}}
\]  

**Example (GILGFVFTL):**  
- Main cluster = #13 (507 TCRs)  
- Clustered GILGFVFTL = 996  
- Consistency = 507 / 996 = 0.509  

Weighted across all epitopes = **0.050**  

---

### 2.5 Adjusted Mutual Information (AMI)  
**Definition:** Agreement between true epitopes and clusters, corrected for chance.  

**Range:** 0 (random) to 1 (perfect).  

**Example:** AMI = **0.027** (very poor).  

---

### 2.6 Precision / Recall / F1 (Weighted)  
**Formulas:**  
\[
\text{Precision}_e = \frac{TP}{TP+FP}, \quad
\text{Recall}_e = \frac{TP}{TP+FN}, \quad
\text{F1}_e = \frac{2 \cdot \text{Precision}_e \cdot \text{Recall}_e}{\text{Precision}_e + \text{Recall}_e}
\]  

Weighted average: multiply by epitope support \(N_e/N\).  

**Example (GILGFVFTL):**
- TP = 506, FP = 872, FN = 492  
- Precision = 0.368, Recall = 0.508, F1 = 0.427  
- Weighted (support = 998/5996 = 0.166) →  
  - Precision = **0.061**  
  - Recall = **0.084**  
  - F1 = **0.071**

---

### 2.7 Accuracy (Weighted)  
**Definition:** Proportion of correct predictions across all epitopes.  

**Formula (per epitope):**  
\[
\text{Accuracy}_e = \frac{TP+TN}{TP+TN+FP+FN}
\]  
Weighted by support.  

**Example (GILGFVFTL):** 0.773 unweighted → weighted = **0.128**

---

### 2.8 Support  
**Definition:** Number of clustered TCRs used for evaluation.  

**Example:** 5996  

---

### 2.9 Mean Cluster Size  
**Formula:**  
\[
\text{Mean size} = \frac{N_{\text{clustered}}}{C}
\]  

**Example:** 5996 / 16 = **374.75**

---

### 2.10 Small Clusters  
**Definition:** Count of clusters with ≤10 TCRs.  

**Example:** 4 small clusters (sizes 7, 3, 3, 2)  

---

## 3. Epitope-Specific Metrics (`epscores`)  

Unweighted metrics are also reported **per epitope**.  

| Epitope    | Purity | Retention | Consistency | Precision | Recall | F1 | Support |
|------------|--------|-----------|-------------|-----------|--------|----|---------|
| GILGFVFTL  | 0.368  | 0.998     | 0.508       | 0.061     | 0.084  | 0.071 | 998 |
| ELAGIGILTV | 0.356  | 1.000     | 0.298       | 0.040     | 0.052  | 0.045 | 1000 |
| RAKFKQLL   | 0.349  | 1.000     | 0.259       | 0.033     | 0.043  | 0.037 | 1000 |
| NLVPMVATV  | 0.224  | 1.000     | 0.236       | 0.036     | 0.049  | 0.042 | 1000 |
| AVFDRKSDAK | 0.216  | 0.999     | 0.253       | 0.036     | 0.017  | 0.023 | 999 |
| KLGGALQAK  | 0.397  | 0.999     | 0.232       | 0.049     | 0.008  | 0.014 | 999 |

---

## 4. Cluster-Level Metrics (`stats.csv`)  

- **cluster** – unique identifier  
- **most_frequent** – epitope with highest count  
- **most_enriched** – epitope with max enrichment ratio  
- **purity_frequent** – fraction of most frequent epitope  
- **purity_enriched** – fraction of most enriched epitope  
- **N** – cluster size  
- **Nd** – number of distinct epitopes  
- **model** – clustering method  

**Example (Cluster 13):**  
- N = 1378  
- most_frequent = GILGFVFTL (507 TCRs)  
- purity_frequent = 0.368  
- Nd = 4  

---

## 5. Key Insights  

- **High retention** (99.9%): almost no TCRs discarded.  
- **Low purity & consistency**: clusters are strongly mixed; epitopes split.  
- **Low AMI (0.027):** performance close to random assignment.  
- **Best epitope (GILGFVFTL):** highest consistency (51%), but still widely distributed.  
