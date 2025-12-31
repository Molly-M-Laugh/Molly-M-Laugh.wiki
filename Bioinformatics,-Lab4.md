# Bioinformatics Lab 4 Overview

[Home](https://github.com/Molly-M-Laugh/Molly-M-Laugh/wiki)

## Problem Statement

From the templates, finish the method for converting strings of nucleotide characters into an amino acid character by finishing the amino acid dictionary, and writing a loop to obtain three nucleotide characters and add the associated amino acid to the output string, only if it is or is between starting and ending codons. Implement the method for the three test strings. 

As some background to this problem, proteins are made up of amino acids, and are built from cellular mechanisms that involve reading a series of three nucleotides (that is transcribed from DNA, but T replaced with U in the process among other details) or codons. From reading the codons, the ribosome cellular organelle then knows when to start building the protein, what amino acid (AA) to add, and when the end of the protein sequence is. A chart of known nucleotide sequences to amino acid is shown below (- means any of UCAG in that position):

| Codon | AA Abbrev.      | Codon | AA Abbrev. |
| :-:   | :-:             | :-:   | :-:        |
| AUG   | Met (M) - Start | UC-, AGC, AGU | Ser (S) |
| UGA   | END (no AA)     | CU-, UUA, UUG | Leu (L) |
| UAG   | END (no AA)     | UUU, UUC | Phe (F) |
| UAA   | END (no AA)     | CAG, CAA | Gln (Q) |
| UAC, UAU | Try (Y)      | CC-   | Pro (P)    |
| UGG   | Trp (W)         | AC-   | Thr (T)    |
| UGC, UGU | Cys (C)      | AAC, AAU | Asn (N) |
| AUA, AUC, AUU | Ile (I) | AAG, AAA | Lys (K) |
| AGG, AGA | Arg (R)      | GU-   | Val (V)    |
| GC-   | Ala (A)         | GAU, GAC | Asp (D) |
| GAA, GAG | Glu (E)      | GG-   | Gly (F)    |

## Developer and User Documentation

Due to restrictions on providing the final code, the user and developer documentation was combined. The files were implemented via Pycharm, creating a new project, and renaming main.py to the associated .py file before copying over the starting template code as directed by the course. To use the file, simply press the Run arrow, and a pre-determined test sequence for associated string and list methods will run and print results to the terminal.

## CodeDocs, Source Code

Due to the restrictions of the course (BME:2210), the project can be discussed, but code is not allowed to be shared. Thus, both code and the direct code instructions are unable to be provided in this public repository.