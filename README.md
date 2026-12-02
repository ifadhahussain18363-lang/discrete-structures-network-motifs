# 🔍 Directed Email Network Motif Analysis

<p align="center">
  <strong>Analyzing communication patterns through directed triads, network randomization, and statistical motif detection.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Network%20Analysis-Graph%20Theory-purple" alt="Network Analysis">
  <img src="https://img.shields.io/badge/Method-Degree--Preserving%20Randomization-orange" alt="Randomization">
  <img src="https://img.shields.io/badge/Analysis-Triad%20Motifs-green" alt="Triad Motifs">
</p>

---

## 📌 Overview

This project investigates **structural patterns in a directed email communication network** using concepts from graph theory and network science.

The analysis focuses on identifying **network motifs** and **anti-motifs** within two selected departments. By comparing observed triad frequencies with randomized networks that preserve node in-degree and out-degree, the project identifies communication structures that occur significantly more or less often than expected.

The project uses the **Email-Eu-core dataset**, containing email communication connections and department labels.

---

## 🎯 Objectives

- Clean and preprocess the directed email network.
- Remove self-loops and duplicate directed edges.
- Identify the 20 departments with the highest number of internal email connections.
- Select and extract two departments for comparative analysis.
- Classify connected three-node structures into 13 directed triad classes.
- Generate randomized networks while preserving in-degree and out-degree.
- Calculate Z-scores for each triad class.
- Identify motifs, anti-motifs, and statistically insignificant patterns.
- Compare communication structures between the two departments.

## Project Parameters

| Parameter | Value |
|---|---:|
| R | 9685 |
| Selected pair index | 185 |
| Department A | 8 |
| Department B | 37 |
| Number of randomized networks | 33 |
| Swap multiplier | 6 |
| Random seed | 9685 |

Swap attempts per randomized network:
- Department A: 134 × 6 = 804
- Department B: 99 × 6 = 594

---

## 🧠 Methodology

### 1. Data Cleaning

The original network is processed to:

- Remove self-loops.
- Remove duplicate directed edges.
- Load department labels for network nodes.
- Validate that all nodes in the cleaned network have department assignments.

### 2. Department Selection

Departments are ranked according to the number of internal directed email connections.

The project selects two departments from the top 20 departments:

| Department | Department ID |
|---|---:|
| Department A | 8 |
| Department B | 37 |

The selected departments are analyzed using their internal communication networks.

### 3. Triad Classification

A triad is a group of three nodes connected through directed edges.

The project identifies and counts the **13 connected directed triad classes**. Each triad is classified using a canonical encoding approach that accounts for equivalent node permutations.

### 4. Network Randomization

Randomized networks are generated using a **directed double-edge swap algorithm**.

This randomization method preserves:

- Each node's in-degree
- Each node's out-degree
- The total number of edges

Self-loops and duplicate edges are rejected during the swapping process.

### 5. Statistical Analysis

For each triad class, the observed count is compared with the counts obtained from randomized networks.

The Z-score is calculated as:

\[
Z = \frac{N_{\text{observed}}-\mu_{\text{random}}}
{\sigma_{\text{random}}}
\]

Where:

- \(N_{\text{observed}}\) = observed triad count
- \(\mu_{\text{random}}\) = mean count across randomized networks
- \(\sigma_{\text{random}}\) = population standard deviation of randomized counts

### 6. Motif Classification

Triad classes are categorized using the following thresholds:

| Z-score | Classification |
|---|---|
| \(Z > 2\) | Motif |
| \(Z < -2\) | Anti-motif |
| \(-2 \leq Z \leq 2\) | Neither |

A **motif** occurs significantly more frequently than expected, while an **anti-motif** occurs significantly less frequently than expected under the randomized-network comparison.

---

## 🛠️ Technologies Used

- **Python** — Core implementation
- **Graph Theory** — Directed network analysis
- **Combinatorics** — Triad enumeration and classification
- **Randomization Algorithms** — Degree-preserving edge swaps
- **Statistics** — Mean, population standard deviation, and Z-scores
- **Pandas** — Results processing and chart preparation
- **Matplotlib** — Data visualization
- **Unittest** — Testing and validation

---

## 📂 Project Structure

```text
discrete-structures-network-motifs/
│
├── dataset/
│   ├── email-Eu-core.txt
│   ├── email-Eu-core-department-labels.txt
│   └── README.md
│
├── docs/
│   ├── README.txt
│   ├── T4_HAND_WORKED_EXAMPLE.md
│   └── T7_T8_findings.md
│
├── output/
│   ├── cleaned_edges.txt
│   ├── department_A_edges.txt
│   ├── department_A_nodes.txt
│   ├── department_A_z_scores.csv
│   ├── department_B_edges.txt
│   ├── department_B_nodes.txt
│   ├── department_B_z_scores.csv
│   ├── department_counts.csv
│   ├── department_triad_motif_z_scores.png
│   ├── project_parameters.txt
│   └── top20_departments.txt
│
├── src/
│   ├── data.py
│   ├── experiment.py
│   ├── main.py
│   ├── plot_motifs.py
│   ├── randomization.py
│   ├── triad_classification.py
│   └── triad_counting.py
│
├── tests/
│   ├── test_randomization.py
│   └── test_triad_classification.py
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ifadhahussain18363-lang/discrete-structures-network-motifs.git

### 2. Navigate to the Project Directory

```bash
cd discrete-structures-network-motifs
```

### 3. Install Dependencies

```bash
pip install pandas matplotlib numpy
```

---

## ▶️ How to Run

Run the following commands from the **project root directory**.

### Step 1 — Clean the Dataset and Rank Departments

```bash
python src/data.py
```

This cleans the email network, calculates internal department connections, and generates the department-ranking files.

### Step 2 — Select Departments and Extract Subgraphs

```bash
python src/main.py
```

This selects the two departments and saves their internal network nodes, edges, and experiment parameters.

### Step 3 — Count Connected Triads

```bash
python src/triad_counting.py
```

This counts the 13 connected triad classes for both selected departments.

### Step 4 — Perform Randomization and Calculate Z-Scores

```bash
python src/experiment.py
```

This generates randomized networks, calculates triad statistics, classifies motifs and anti-motifs, and saves the results as CSV files.

### Step 5 — Generate the Comparison Chart

```bash
python src/plot_motifs.py
```

The resulting chart is saved to:

```text
output/department_triad_motif_z_scores.png
```

---

## 📊 Results & Findings

The analysis identifies shared and department-specific communication structures.

### Shared Motifs

Both departments contain the following motif classes:

- **Triad Class 8**
- **Triad Class 13**

These structures occur more frequently than expected in the degree-preserving randomized networks.

### Shared Anti-Motifs

Both departments show anti-motif patterns in:

- **Triad Class 1**
- **Triad Class 2**
- **Triad Class 10**

### Department-Specific Anti-Motifs

| Department | Additional Anti-Motif Classes |
|---|---|
| Department A (ID 8) | 6, 7, 12 |
| Department B (ID 37) | 4, 5 |

These differences suggest that the two departments share some communication patterns while differing in other smaller-group interaction structures.

### Z-Score Comparison

The chart compares the Z-scores of all 13 triad classes across both departments.

![Triad Motif Z-score Comparison](output/department_triad_motif_z_scores.png)

*Values above +2 indicate motifs; values below −2 indicate anti-motifs.*

---

## 🧪 Testing

The project includes unit tests for triad classification and network randomization.

Run the tests from the project root:

```bash
python -m unittest discover -s tests
```

The tests check important properties such as:

- Degree preservation during randomization
- Edge-count preservation
- Prevention of self-loops
- Reproducibility with fixed random seeds
- Triad classification correctness

---

## 📁 Output Files

| File | Description |
|---|---|
| `cleaned_edges.txt` | Cleaned directed network |
| `department_counts.csv` | Internal edge counts for departments |
| `top20_departments.txt` | Top 20 departments by internal edges |
| `department_A_nodes.txt` | Nodes belonging to Department A |
| `department_A_edges.txt` | Internal edges of Department A |
| `department_B_nodes.txt` | Nodes belonging to Department B |
| `department_B_edges.txt` | Internal edges of Department B |
| `department_A_z_scores.csv` | Triad statistics for Department A |
| `department_B_z_scores.csv` | Triad statistics for Department B |
| `department_triad_motif_z_scores.png` | Motif Z-score comparison visualization |
| `project_parameters.txt` | Parameters used in the experiment |

---

## 🔬 Reproducibility

The experiment uses a fixed random seed:

```text
Random Seed: 9685
```

The randomization process is designed to be reproducible, allowing the analysis to be repeated with the same configuration.

---

## 📌 Conclusion

This project demonstrates how graph theory, directed triad classification, degree-preserving randomization, and statistical analysis can be combined to study communication networks.

By comparing two departmental email networks, the analysis reveals recurring communication structures, patterns that are less common than expected, and differences between the departments.

The results provide a structural perspective on email communication patterns without making assumptions about the reasons behind individual communication behavior.

---

## 👥 Contributors

This project was developed as part of an academic project on **Discrete Structures and Network Analysis**.

1. **Ifadha Hussain** - **25i-3203**
2. **Fathima Haseefa** - **25i-2223**
3. **Shazneen Ossen** - **25i-1055**
4. **Reema Rizwan** - **25i-3204**

### Individual Contributions

| Member | Tasks | Contribution |
|---|---|---|
| Shazneen Ossen | T1–T2 | Dataset cleaning, department ranking, parameter selection, and subgraph extraction. |
| Ifadha Hussain | T3–T4 | Directed triad classification and counting for both selected departments. |
| Reema Rizwan | T5–T6 | Degree-preserving network randomization and Z-score calculation. |
| Fathima Haseefa | T7–T8 | Grouped bar chart generation and interpretation of results. |

---

<p align="center">
  <strong>Directed Networks • Graph Theory • Triad Motifs • Statistical Analysis</strong>
</p>

