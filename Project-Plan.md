# **Genome Analysis Project : The draft genome of tropical fruit durian (Durio zibethinus)**
Sofía Hernández


--- 
## Project Overview

### Aim
The aim of the project is to re-analyze and re-evaluate the biological conclusions from the article "The draft genome of tropical fruit durian (Durio zibethinus)" from a subset of the genome (one chromosome - 6). In this article, the genome sequencing and assembly data of Durio zibethinus was studied, specifically the Musang King cultivar, in order to gain insights into its genetic makeup, evolutionary history, and potential agronomic traits. The research seeks to address questions related to the genetic diversity, structural organization, and functional characteristics of the durian genome, with a focus on understanding the genetic basis of aroma production and fruit ripening.

### Research Questions:
- What is the genetic structure and diversity of the Durio zibethinus genome?
- How does the durian genome compare to other related plant species?
- What are the molecular mechanisms underlying aroma production and fruit ripening in durian?
- Are there specific gene families or pathways associated with key agronomic traits in durian?

---
## Project details

### Main Analyses/Software Pipeline
![workflow (1)](https://github.com/5ofiaH/GenomeAnalysis-SHV/assets/127136998/d98d2d64-0816-401a-878e-f0a70f768f36)

  1. Reads preprocessing: trimming + quality check (before and after)
  2. Genome assembly of PacBio reads
  3. Correction of the assembly with Illumina reads
  4. Assembly quality assessment
  5. Structural and functional annotation
  6. Differential expression analyses


## Data Management: 
For the data management of my project, I will create 4 folders metadata {folder_info}, code, raw data {illumina_data, pacbio_data, transcriptome (trimmed and untrimmed)}. I will make chances as I go. 

## Time Frame (Time Plan)

![Screenshot 2024-03-27 at 8 27 38 p m](https://github.com/5ofiaH/GenomeAnalysis-SHV/assets/127136998/e9d90c71-60d2-409f-9857-e27b2baa7558)


## Daily Logs
| Date       | Time Spent | Activity                                      |
|------------|------------|-----------------------------------------------|
| 2024-03-25 | 2 hours    | Started writing the project plan |
| 2024-03-27 | 2 hours    | Started writing the README file |
2024-03-27 | 3 hours    | Continued writing the project plan |
| 2024-03-28 |  30 min    | I added the data managment               |
| 2024-04-09 |  5 hours    | Started the Read Quality Control |
| 2024-04-12 | 3 hours    | I ran Flye, Trimmomatic                   |
| 2024-04-16 | 1 hours    | I FINALLY could run BWA and i have them already sorted and ready, i will continue with QUAST and pilon :)|
| 2024-04-12 | 3 hours    | Pilon, quast again and started running repeatmasker |
| ...        | ...        | ...                        |



