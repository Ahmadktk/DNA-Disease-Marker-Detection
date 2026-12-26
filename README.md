# DNA Sequence Alignment for Disease Marker Detection

**How much of a gene can change before it causes disease?**

Semester project for CS332 Design and Analysis of Algorithms, Air University, Islamabad.

A disease marker is a small, known change in a gene. To find it, a person's DNA has to be compared with a normal copy. One missing letter shifts every letter after it, so a simple letter by letter comparison fails. This project compares several algorithms on three real human genes: HBB (sickle cell anaemia), CFTR (cystic fibrosis) and BRCA1 (breast and ovarian cancer).

## Files

| File | What it is |
|---|---|
| `DNA_Disease_Marker_Project.ipynb` | The complete code with all results and charts |
| `DAA PROJECT_DATASET/` | The gene and RNA sequences from NCBI, and the test files |
| `DNA_Dashboard.html` | Interactive dashboard, works without internet |
| `DNA_Project_Report.docx` | The project report |

## How to run

1. Install the libraries:

   ```
   pip install jupyter numpy pandas matplotlib numba
   ```

2. Keep the folder `DAA PROJECT_DATASET` next to the notebook.
3. Open the notebook in VS Code or Jupyter and choose **Run All**. The last part creates the dashboard and opens it in the browser.

To see only the dashboard, download `DNA_Dashboard.html` and open it in a browser. Python is not needed for this.

In Google Colab, put the dataset folder in *My Drive*. The first cell connects Google Drive.

## Algorithms

| Task | Technique | Time |
|---|---|---|
| Compare letter by letter | Simple loop | Θ(n) |
| Quick alignment | Greedy | O(m + n) |
| Best alignment (Needleman-Wunsch) | Dynamic programming | Θ(mn) |
| Align whole genes | Divide and conquer with hashing | O(n log n) for similar sequences |
| Find the exons | Greedy with hashing | About linear |
| Connect the 368 versions of BRCA1 | Minimum spanning tree (Prim) | O(V²) |

## Main results

- Dynamic programming found the one real change in all four test patients. The greedy method was wrong in two of them.
- The program judged all six samples of a blind test correctly.
- Divide and conquer needed 423 times less work than the full table for BRCA1 and 2,037 times less for CFTR, with the same best score.
- For the protein it matters less how many letters are lost or added than whether their number is a multiple of three.

## Limits

The program knows only four disease markers. It is a course project and not a medical test.

## Group members

Ahmad Rahim, Toufeeq Qader, Abdul Hannan, Yasar Hameed, Muhammad Imran Anwari

## Data source

All sequences come from the [National Center for Biotechnology Information (NCBI)](https://www.ncbi.nlm.nih.gov/gene/).
