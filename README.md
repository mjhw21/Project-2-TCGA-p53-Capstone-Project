# Project-2-TCGA-p53-Capstone-Project

## What is the question?
TP53 is the most frequently mutated gene found in human cancer, whereas p53 is a transcription factor that can switch on a target gene when a cell is damaged. The aim of these experiments are to work out whether a gene's expression responds to a loss of p53 function in human tumours and then ask what the results of this are.

## My gene and cancer type
- Gene: AURKA - Aurora Kinase A
- Cancer Type: PRAD - Prostate Adenocarcinoma

## Conclusion of the study
AURKA is higher in TP53 mutant prostate cancer, with a median difference of +0.70 on the log2 scale (p=2.7e-7). This suggests that it behaves like a proliferation gene and is actually held back by p53, instead of being a direct target

## What the notebooks do?

01_cohort_table - cleans the raw data and then builds the cohort Table 1 (with 548 samples from 495 patients)

02_p53_analysis - Creates a expression landscape across the cancer types, and compares tumour vs non-tumour and TP53 mutant vs wild-type in a figure and creates an answer at the end of what this means

03_extension - (optional) I chose Option A: This tests whether TP53 deletion, not just mutation changes AURKA in wild-type tumours, this helps verify my results and slightly changed my previous ones.

## Key results
- AURKA is higher in PRAD tumours than in normal prostate (difference +1.17 log2, p = 3.9e-27)
  
- AURKA is higher in TP-53 mutants then wild-type tumours (+0.70 log2, p = 2.7e-7, 58 mutanats vs 434 wild-type)
  
- Extension Question - from wild-type tumours, those with a TP53 deletion also have higher AURKA (+0.32 log2, p = 0.031, 74 deleted vs 352 normal copies), this is in the same direction but with a smaller effect then mutations

## How to run 
1. Open a notebook in google colab
2. type your Sussex username into 'STUDENT_ID' in the setup cell
3. Run the cells from the top. The data files download automatically
4. Run the notebooks in order, each one is independent though if need be.
