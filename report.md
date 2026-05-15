# Viterbi Algorithm Assignment Report

## 1. Objective
The goal of this assignment was to implement the **Viterbi Algorithm** on a Hidden Markov Model (HMM) for gene structure prediction, specifically for Exon and Intron detection. 

## 2. What Was Done
The notebook `Assignment_HMM_and_Viterbi_Complete.ipynb` contains a complete and structured implementation of the Viterbi algorithm in Python. The following key steps were accomplished:

1. **Setup of HMM Parameters**:
   - **States**: 5 states defined (`s` for start, `E` for exon, `5` for 5' splice site, `I` for intron, `e` for end).
   - **Transition & Emission Matrices**: Defined as NumPy arrays with specific probabilities for each state transition and nucleotide emission (A, C, G, T).
   - **Query Sequence**: Defined as `CTTCATGTGAAAGCAGACGTAAGTCA` (length 26).

2. **Log-Probability Helper**:
   - Implemented a function `get_log_prob_for_state_path` to compute the log-probability of any fully specified state path. This allows for direct comparison of candidate paths.

3. **Viterbi Algorithm Implementation**:
   - **Single-Cell Computation**: Created a function `calculate_prob_for_a_node` to compute the maximum log-probability reaching a specific cell in the Viterbi matrix.
   - **Matrix Initialisation**: Initialised the `viterbi_value_matrix` (to store log-probabilities) and `viterbi_trace_matrix` (to store predecessor pointers) using the first nucleotide and the start state `s`.
   - **Dynamic Programming**: Populated the rest of the Viterbi matrix by iterating through each column (nucleotide) and calculating the most probable transitions.
   - **Traceback**: Implemented the `traceback` function to follow the pointers backwards from the highest probability state in the last column to recover the optimal hidden-state path.

4. **Result Verification and Visualisation**:
   - **Path Comparisons**: The notebook calculates and compares the log-probabilities of predefined candidate paths (like `k1`, `k2`, ..., `only_E`) against the optimal Viterbi path.
   - **Matrix Display**: Provided a pandas DataFrame output of both the Viterbi Value and Trace matrices for easy debugging and visual inspection.
   - **Step-by-Step Trace**: Implemented a detailed step-by-step trace showing the nucleotide, state transition, emission probabilities, and cumulative log-probability at each position.

## 3. Final Results
The notebook successfully computes the optimal path for the given query sequence `CTTCATGTGAAAGCAGACGTAAGTCA`.

Based on the execution output, the results are:
- **The Optimal Path**: `EEEEEEEEEEEEEEEEEEEEEEEEEE` (the sequence is predicted to be entirely Exon).
- **Final Log-Probability**: `-38.67767`
- **Detailed Trace**: The traceback shows that the algorithm correctly initializes at the start state `s`, transitions to Exon `E` for the first nucleotide, and remains in the Exon state `E` for all subsequent 25 nucleotides.

The complete implementation operates safely in **log-space** to prevent floating-point underflow, effectively solving the gene structure prediction task as outlined in the assignment.
