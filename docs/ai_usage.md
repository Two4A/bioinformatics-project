# AI Use Log
- Tool/model & version: ChatGPT's GPT-6 Free edition was the primary AI tool used. Gemini 3.5 Flash integrated within Google Colab was occasionally used to directly address runtime errors in the Google Colab notebook. 
  
- What I asked for: Assistance in setting up a machine learning model for the final bioinformatics project that aligns with the project guidelines and criteria. Additional assistance in properly addressing questions regarding the machine learning approach to the bioinformatics project.  
  
- Snippet of prompt(s):
> "Could you help me find a single-cell prostate cancer dataset, at least one for training and some that can be withheld as a test dataset? Provide a link to these."
> 
> "Could you provide the description of the preprocessing steps I am taking and provide the first code cells I should run in a Colab Notebook to begin my project? Note I want all code to be runnable using Google Colab's free run limits."

- Snippet of output(s):

> How to find the CELLxGENE Prostate Datasets
> Go to your web browser and search for "CZ CELLxGENE Discover".
> Once on the homepage, click on the "Datasets" or "Collections" tab.
> In the search bar on their site, type "Prostate Cancer".
> You will find the major study titled "Single-cell map of diverse immune phenotypes in the metastatic prostate cancer microenvironment" (by the Tucci et al. group or similar) and the "Healthy and hyperplastic human prostate" atlas. You can download these directly as .h5ad files, which Scanpy reads perfectly!
> 
> How to find the GEO Datasets (NCBI)
> Search on Google for "NCBI GEO".
> In the GEO database search bar, type the accession number "GSE141445" or "GSE176031".
> This will take you directly to the study pages:
> GSE141445 is the Single-cell RNA sequencing of human prostate cancer study.
> GSE176031 is the Single-cell RNA-seq of primary prostate cancer and matched normal tissues study.
> Scroll to the bottom of the page to the "Supplementary file" section to download the count matrices (often named GSE141445_family.tar.gz or similar matrix files).
> 
> How to find the Broad Single Cell Portal Dataset
> Search for "Broad Single Cell Portal" in your browser.
> In their main portal search bar, type "Prostate Cancer".
> Look for the study named "Single-cell RNA-seq of human prostate cancer microenvironment". You can download the metadata and expression files directly from their portal after a free sign-in.
> 
> Preprocessing methodology for your project
> For this assignment, I recommend a relatively lightweight workflow using GSM4203181's raw UMI count matrix, rather than downloading FASTQ files or reproducing the original study's full preprocessing pipeline.
> Your project will investigate whether gene-expression patterns can distinguish cells with relatively high versus low ERG expression in prostate cancer. The analysis will focus on putative epithelial cells and use patient identity to prevent cells from the same patient appearing in both training and test sets.
  
- What I changed before committing: Phrasing, some variable names, spaces in code. Added certain comments to improve understanding of how AI-generated code works and what certain lines do.
  
- How I verified correctness (tests, sample data): Data outputs were analyzed manually to ensure leakage was not present.
