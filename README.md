# Pedro Afonso

Bioinformatics student at FCUP (University of Porto), 3rd year. I work with biological data, from raw reads to results, and I like projects where the output can be checked against something real.

I'm looking for a curricular internship in genomics, omics data analysis or biomedical machine learning.

## My projects

| Project | What it is | Tools |
|---|---|---|
| [rna-seq-differential-expression](https://github.com/PedroA35/rna-seq-differential-expression) | Bulk RNA-seq differential expression of lung adenocarcinoma versus normal tissue (GSE140343), from raw reads to results. | Galaxy, fastp, STAR, featureCounts, DESeq2, R, Quarto |
| [predictive-qsar-explorer](https://github.com/PedroA35/predictive-qsar-explorer) | Web platform for virtual screening and activity prediction against four therapeutic targets, built on ChEMBL data. | Python, RDKit, scikit-learn, XGBoost, Streamlit |
| [penalty-direction-predictor](https://github.com/PedroA35/penalty-direction-predictor) | Work in progress. Predicts the direction of a football penalty before ball contact, from body pose in video. | Python, YOLOv8-Pose, scikit-learn |
| [gradient-boosting-imbalanced](https://github.com/PedroA35/gradient-boosting-imbalanced) | Implementation and analysis of gradient boosting models on imbalanced datasets. | Python, Jupyter |

**Notes on the projects**

- **RNA-seq:** results are compared with the known biology of the disease. They come from 4 pairs of the original 51-patient cohort, so this is a consistency check, not an independent validation.
- **QSAR:** for each target (thrombin, BACE-1, CDK2, EGFR), it trains gradient boosting, random forest and XGBoost on Morgan fingerprints and keeps the model with the best test ROC-AUC (0.93 for thrombin, 0.87 for BACE-1).
- **Penalties:** YOLOv8-Pose extracts 17 joints, and biomechanical features normalised by trunk length are evaluated at 50%, 75% and 100% of the run-up, to see when the intent becomes visible. Cross-validation is grouped by player and compared with a majority-class baseline. I keep adding penalties to improve the model.

## Coursework (group projects, FCUP)

- [Heart murmur detection](https://github.com/amarcos20/FCUP-DL-ML2) (Machine Learning II): murmur classification from phonocardiograms, evaluated per patient. My part: I designed the 2D CNN on log-mel spectrograms and tested an early CNN + MLP probability-blending ensemble. The submitted model, a bidirectional GRU, was developed by other members of the group.
- [AlphaFold 2 vs 3](https://github.com/amarcos20/FFUP-OMICS-ALPHAFOLD) (Omics): comparison of pLDDT, RMSD and TM-score. My part: writing the report and checking the consistency of the values.
- [Caffeine and Parkinson's disease](https://github.com/amarcos20/FCUP-EPIDEMIOLOGY) (Epidemiology, FCUP/ICBAS): case-control study protocol. I took part in every stage: study design, calculations, writing and presentation.
- [Drug design: Abl tyrosine kinase inhibitors](https://github.com/amarcos20/FCUP-CADD): docking and ADMET comparison of inhibitors and their modified analogues. My part: analysis of compound 35 (docking pose, distance measurements in PyMOL, SwissADME properties) and a first structural modification guided by our instructor. After correcting the structure used as SwissADME input, the N-OH change raised TPSA from 105 to 116 Å² and left lipophilicity, solubility and structural alerts essentially unchanged.
- *Staphylococcus aureus* genome assembly and annotation: reproducible pipeline with Illumina, Nanopore and hybrid assemblies. My part: the Nanopore branch (Flye, Medaka) and the report. The repository is private, so I'm happy to walk through it on request.

## Toolbox

| Area | Tools |
|---|---|
| Languages | Python, R, SQL, Java |
| RNA-seq | Galaxy, FastQC, fastp, STAR, featureCounts, MultiQC, DESeq2, clusterProfiler |
| Genome assembly | SPAdes, Unicycler, Flye, Medaka, QUAST, BUSCO, Prokka, NanoPlot |
| Machine learning | scikit-learn, XGBoost, PyTorch, SciPy, random forest, gradient boosting, CNNs |
| Cheminformatics and structure | RDKit, ChEMBL, PyMOL, VMD, SwissADME |
| Environments and reporting | Linux, Conda, Apptainer (with a Docker alternative), Git, Quarto |

## Football and data

I play football in the top division of the Aveiro district, and I like turning what happens on the pitch into data problems. The penalty project is the first of those.

## NUBI

I co-founded NUBI, a student-led initiative that connects bioinformatics students with companies and researchers. I handle logistics and partner outreach, among other things, and we've hosted events with Loka and with a speaker from EMBL-EBI.

[LinkedIn](https://www.linkedin.com/company/nubiup/) · [Instagram](https://www.instagram.com/nubiup/)

## Contact

[pedromafonso06@gmail.com](mailto:pedromafonso06@gmail.com) · [LinkedIn](https://www.linkedin.com/in/pedro-afonso-282a43294/)
