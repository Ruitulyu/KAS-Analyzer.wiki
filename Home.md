# Welcome to the KAS-pipe2 wiki!

<img src="https://github.com/Ruitulyu/KAS-pipe2/blob/main/image/faq.png" width="250" height="250"> 

### Feel free to suggest questions or report troubleshooting and feedback, please post to the [github issues](https://github.com/Ruitulyu/KAS-pipe2/issues) or send emails to the authors: lvruitu@gmail.com.

## 1. How to analyze KAS-seq data from species, which is not supported in KAS-pipe2?

If you want to analyze the KAS-seq data from a rare species using KAS-pipe2, feel free to send the reference genome sequence and gene annotation to the authors: lvruitu@gmail.com or post the download link to KAS-pipe2 GitHub [issue](https://github.com/Ruitulyu/KAS-pipe2/issues) or [discussion](https://github.com/Ruitulyu/KAS-pipe2/discussions) session. We will update the new species to KAS-pipe2 as soon as possible. 

## 2. Do I need to install or activate KAS-pipe2 conda environment every time I use KAS-pipe2? 

KAS-pipe2 included many popular tools people use in the NGS field, e.g bwa, bowtie2, deeptools, bedtools, samtools or homer. So after the installation of KAS-pipe2, you need to make sure all the required tools can be revoked in your system via 'KAS-pipe2 install -check', if all of the required tools have been already installed in your system, you don't need to activate KAS-pipe2 conda environment when you use KAS-pipe2. However, I still recommend you activate KAS-pipe2 conda environment when you want to generate some plots or perform differential KAS-seq analysis, because these tools usually need to load some R packages.

## 3. How can I tell if my KAS-seq or spKAS-seq is working well? 

## 4. How many mapped reads are required for regular KAS-seq or spKAS-seq data?

## 5. How to determine the library complexity?

## 6. How to perform normalization for KAS-seq data? 

## 6. What is single-stranded enhancers?

## 7. What is the pausing index?

## 8. What is the termination index?

## 9. Which region type can I use to perform regular or time-course (TC) differential KAS-seq analysis?

## 10. How many replicates are required to perform a differential KAS-seq analysis? 

## My question wasn't answered here
Please post your question to the [github discussion](https://github.com/Ruitulyu/KAS-pipe2/discussions) and ask your question there.