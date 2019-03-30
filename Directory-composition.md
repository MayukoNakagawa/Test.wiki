
```
Main directory
|
├ metadata
|  └ meta_data.tsv
|
├ Sample_reads
|  ├ xxxx_Sx_L001_R1_001.fastq.gz
|  ├ xxxx_Sx_L001_R2_001.fastq.gz
|  └ ....
|
├ Reference_Data
|  ├ Silva132-00
|  |  ├ silva-132-99-515-806-nb-classifier.qza
|  |  └ silva-132-99-nb-classifier.qza
|  └ ...other references...
| 
├ Results
|  ├ Fastqc_Report
|  |  ├ xxxx_fastqc.html
|  |  └ xxxx_fastqc.zip
|  |
|  ├ Phix-removed
|  |  ├ xxxx_Sx_L001_R1_001.fastq.gz
|  |  ├ xxxx_Sx_L001_R2_001.fastq.gz
|  |  └ ....
|  | 
|  ├ Illumina_Adapter_Removed
|  |  ├ xxxx_Sx_L001_R1_001.fastq.gz
|  |  ├ xxxx_Sx_L001_R2_001.fastq.gz
|  |  └ ....
|  |
|  ├ Primer-filtered
|  |  ├ xxxx_Sx_L001_R1_001.fastq.gz
|  |  ├ xxxx_Sx_L001_R2_001.fastq.gz
|  |  └ ....
|  |
|  ├ Demux
|  |  ├ demux-paired-end.qza
|  |  └ demux-paired-end-stat.qzv
|  |
|  ├ Denoised-paired
|  |  ├ rep-seqs-dada2.qza
|  |  ├ stats-dada2.qza
|  |  ├ table-dada2.qza
|  |  └ view
|  |     ├ rep-seqs.qzv
|  |     └ table.qzv
|  |
|  ├ Taxonomic-analysis
|  |  ├ taxa-bar-plots.qzv
|  |  ├ taxonomy.qza
|  |  └ taxonomy.qzv
|  |
|  └ Phylogenic_diversity
|     ├ aligned-rep-seqs.qza
|     ├ masked-aligned-rep-seqs.qza
|     ├ unrooted-tree.qza
|     └rooted-tree.qza
|  
├ Scripts
|  ├ 1-download_software_MAC_OS.sh
|  ├ 16S_qiime2_pipeline.sh
|  
└ Software
   ├ bbmap
   └ fastqc
```