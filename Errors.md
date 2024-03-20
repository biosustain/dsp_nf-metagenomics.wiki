## Error 1
_This error happened after pulling the last version of the repository from GitHub_

### 1) nextflow.config
`params {
  /* Input, genomes, databases and output parameters */
  reads = 'az://retrievefastq/ERR1713338/*_{1,2}.fastq.gz'
  host_genome = 'az://orange/host_genome/GCF_022201045.2_DVS_A1.0_genomic.fna'
  genomedir = "az://orange/host_genome"
  multiqc = "$projectDir/multiqc"
  outdir = 'az://retrievefastq/results'
  metaphlan_db = "az://orange/databases/metaphlan_db"
`

In these parameters I have:
- adapted my container path in Azure
- removed eggnogdb as I do not have it (in theory was not necessary, just convert a command in the end in the *workflow* part)
- added "return" in main.nf to stop the analysis exactly before eggnogdb / change into comments parts which contains eggnodb

### 2) run the main.nf
`nextflow run main.nf -profile az_test -w az://orange -ansi-log false -resume -with-dag dag.png
`

`-profile`: This option allows you to specify a configuration profile to use when running the pipeline. Profiles can define specific configurations for different environments (e.g., local, cloud, or cluster execution).

`-w`: Specifies the work directory where Nextflow stores intermediate data (like pipeline execution state, temporary files, etc.).

`az://orange`: Indicates the path to the work directory. In this case, it looks like a path to a storage location in Azure Blob Storage, denoted by the az:// scheme. orange would be the name of the Blob container.

`-ansi-log`: Controls whether Nextflow uses ANSI escape codes to colorize the log output in the console.

`-resume`: Tells Nextflow to resume the execution from where it last stopped. Nextflow will attempt to reuse results from previous runs of the same pipeline, which can save time and resources by not rerunning steps that have completed successfully in the past.

`-with-dag`: This option instructs Nextflow to generate a Directed Acyclic Graph (DAG) of the workflow. The DAG visually represents the execution dependency between the different processes in the pipeline.


### 3) Error message and nextflow.log

`nextflow run main.nf -profile az_test -w az://results -ansi-log false -resume -with-dag dag.png`
`N E X T F L O W  ~  version 23.10.1`
`Launching `main.nf` [elated_cray] DSL2 - revision: 16235454e4`
`projectDir: /home/azureuser/dsp_nf-metagenomics`
`METAGENOMICS - N F   P I P E L I N E`
`===================================`
`host_genome  : az://orange/host_genome/GCF_022201045.2_DVS_A1.0_genomic.fna`
`reads        : az://retrievefastq/ERR1713338/*_{1,2}.fastq.gz`
`genomedir    : az://orange/host_genome`
`metaphlan_db : az://orange/databases/metaphlan_db`
`outdir       : az://retrievefastq/results`

`=============================================================================`
`=                                WARNING                                    =`
`= You are running this script using DSL2 syntax, however it does not        = `
`= contain any 'workflow' definition so there's nothing for Nextflow to run. =`
`=                                                                           =`
`= If this script was written using Nextflow DSL1 syntax, please add the     = `
`= setting 'nextflow.enable.dsl=1' to the nextflow.config file or use the    =`
`= command-line option '-dsl1' when running the pipeline.                    =`
`=                                                                           =`
`= More details at this link: https://www.nextflow.io/docs/latest/dsl2.html  =`
`=============================================================================`


### 4) Problem solving ideas
1. tried a different sample
2. changed the command line parameter `w` with the same name of output dir parameter
3. avoided return because seemed it did not work so convert into comments the process where `eggnog_db` has been used
4. converted lines into comments in the `workflow` part (seems worked)

## Error 2

### 1) run the main.nf
`nextflow run main.nf -profile az_test -w az://orange -ansi-log false -resume -with-dag dag.png

### 2) Error message

`nextflow run main.nf -profile az_test -w az://results -ansi-log false -resume -with-dag dag.png`
`N E X T F L O W  ~  version 23.10.1`
`Launching `main.nf` [angry_poincare] DSL2 - revision: cf4505e7ad`
`projectDir: /home/azureuser/dsp_nf-metagenomics`
`METAGENOMICS - N F   P I P E L I N E`
`===================================`
`host_genome  : az://orange/host_genome/GCF_022201045.2_DVS_A1.0_genomic.fna`
`reads        : az://retrievefastq/ERR1713346/*_{1,2}.fastq.gz`
`genomedir    : az://orange/host_genome`
`metaphlan_db : az://orange/databases/metaphlan_db`
`outdir       : az://retrievefastq/results`

`Uploading local `bin` scripts folder to az://results/tmp/8e/df1ef3c4cdde3e1a2b26eab8402264/bin`
`[ERR1713346, [/retrievefastq/ERR1713346/ERR1713346_1.fastq.gz, /retrievefastq/ERR1713346/ERR1713346_2.fastq.gz]]`
`[b6/b1953f] Submitted process > FASTQC (FASTQC on ERR1713346)`
`[26/b4233c] Submitted process > BUILD_HOST_DB`
`ERROR ~ Error executing process > 'BUILD_HOST_DB'`

`Caused by:`
  `Process `BUILD_HOST_DB` terminated with an error exit status (1)`

`Command executed:`

  `bowtie2-build --threads 4 GCF_022201045.2_DVS_A1.0_genomic.fna host_genome`

`Command exit status:`
  `1`

`Command output:`
  `Settings:`
    `Output files: "host_genome.*.bt2"`
    `Line rate: 6 (line is 64 bytes)`
    `Lines per side: 1 (side is 64 bytes)`
    `Offset rate: 4 (one in 16)`
    `FTable chars: 10`
    `Strings: unpacked`
    `Max bucket size: default`
    `Max bucket size, sqrt multiplier: default`
    `Max bucket size, len divisor: 16`
    `Difference-cover sample period: 1024`
    `Endianness: little`
    `Actual local endianness: little`
    `Sanity checking: disabled`
    `Assertions: disabled`
    `Random seed: 0`
    `Sizeofs: void*:8, int:4, long:8, size_t:8`
  `Input files DNA, FASTA:`
    `GCF_022201045.2_DVS_A1.0_genomic.fna`
  `Total time for call to driver() for forward index: 00:00:00`

`Command error:`
  `Warning: Empty fasta file: 'GCF_022201045.2_DVS_A1.0_genomic.fna'`
  `Warning: All fasta inputs were empty`
  `Error: Encountered internal Bowtie 2 exception (#1)`
  `Command: /usr/local/bin/bowtie2-build-s --wrapper basic-0 --threads 4 GCF_022201045.2_DVS_A1.0_genomic.fna host_genome `

`Work dir:`
  `az://results/26/b4233c6e19e5ffda6e2ec994c30d05`

`Tip: you can try to figure out what's wrong by changing to the process work dir and showing the script file named `.command.sh``

 `-- Check '.nextflow.log' file for details`
`Oops .. something went wrong`
`WARN: Killing running tasks (1)`
`WARN: Graphviz is required to render the execution DAG in the given format -- See http://www.graphviz.org for more info.`

Given this error `ERROR ~ Error executing process > 'BUILD_HOST_DB'` the next step will be to implement a process to avoid a guest otherwise upload a "random" host so that the pipeline works.

## Error 3

### 1) run the main.nf
`nextflow run main.nf -profile az_test -w az://orange -ansi-log false -resume -with-dag dag.png

### 2) Error message

This error message occurs after removing the the `path host_genome` in the process QC and `index_ch` in the workflow. 

`Uploading local `bin` scripts folder to az://orange/tmp/23/dad1ed88a062a6145c22ec05e6737f/bin`
`[ERR1713346, [/retrievefastq/ERR1713346/ERR1713346_1.fastq.gz, /retrievefastq/ERR1713346/ERR1713346_2.fastq.gz]]`
`[cb/2c4805] Submitted process > QC (Kneaddata on ERR1713346)`
`[47/802ddf] Submitted process > FASTQC (FASTQC on ERR1713346)`
`ERROR ~ Error executing process > 'QC (Kneaddata on ERR1713346)'`

`Caused by:`
  `Process `QC (Kneaddata on ERR1713346)` terminated with an error exit status (1)`

`Command executed:`

  `kneaddata -i1 ERR1713346_1.fastq.gz -i2 ERR1713346_2.fastq.gz     --threads 8 	--reference-db host_genome 	--output . 	--bypass-trim`
  
  `mkdir -p kneaddata_logs`
  `mv ERR1713346_1_kneaddata.log kneaddata_logs/`

`Command exit status:`
  `1`

`Command output:`
  `(empty)`

`Command error:`
  `ERROR: Unable to find bowtie2 index files in directory: /mnt/batch/tasks/workitems/job-a610daf13c7b00a23b53-QC/job-1/nf-cb2c480510c58ed288542f0398cae3ef/wd/host_genome`

`Work dir:`
  `az://orange/cb/2c480510c58ed288542f0398cae3ef`

`Tip: you can replicate the issue by changing to the process work dir and entering the command `bash .command.run``

 `-- Check '.nextflow.log' file for details`
`Oops .. something went wrong`
`WARN: Killing running tasks (1)`
`WARN: Graphviz is required to render the execution DAG in the given format -- See http://www.graphviz.org for more info.`


## Error 4

### 1) run the main.nf
`nextflow run main.nf -profile az_test -w az://orange -ansi-log false -resume -with-dag dag.png

### 2) Error message

This error message occurs after removing the `--reference-db host_genome` in `kneaddata` 

`Uploading local `bin` scripts folder to az://orange/tmp/a6/bcc6073bec733a7b4b193794a9814a/bin`
`[ERR1713346, [/retrievefastq/ERR1713346/ERR1713346_1.fastq.gz, /retrievefastq/ERR1713346/ERR1713346_2.fastq.gz]]`
`[02/b3c0b0] Submitted process > QC (Kneaddata on ERR1713346)`
`[66/3bdcc0] Submitted process > FASTQC (FASTQC on ERR1713346)`
`ERROR ~ Error executing process > 'QC (Kneaddata on ERR1713346)'`

`Caused by:`
  `Process `QC (Kneaddata on ERR1713346)` terminated with an error exit status (1)`

`Command executed:`

  `kneaddata -i1 ERR1713346_1.fastq.gz -i2 ERR1713346_2.fastq.gz     --threads 8 	--output . 	--bypass-trim`
  
  `mkdir -p kneaddata_logs`
  `mv ERR1713346_1_kneaddata.log kneaddata_logs/`

`Command exit status:`
  `1`

`Command output:`
  `Decompressing gzipped file ...`
  
  `Decompressing gzipped file ...`
  
  `Reformatting file sequence identifiers ...`
  
  `Reformatting file sequence identifiers ...`
  
  `Initial number of reads ( /mnt/batch/tasks/workitems/job-101f51bdea810a457fef-QC/job-1/nf-02b3c0b0a2d436eb29a216b10ec57dd0/wd/reformatted_identifierskxgtnfmc_decompressed_7533av6e_ERR1713346_1 ): 28198167.0`
  `Initial number of reads ( /mnt/batch/tasks/workitems/job-101f51bdea810a457fef-QC/job-1/nf-02b3c0b0a2d436eb29a216b10ec57dd0/wd/reformatted_identifiersn02wwxff_decompressed_ev4mllp8_ERR1713346_2 ): 28198167.0`
  `Bypass trimming`
  `Total reads after trimming ( /mnt/batch/tasks/workitems/job-101f51bdea810a457fef-QC/job-1/nf-02b3c0b0a2d436eb29a216b10ec57dd0/wd/reformatted_identifierskxgtnfmc_decompressed_7533av6e_ERR1713346_1 ): 28198167.0`
  `Total reads after trimming ( /mnt/batch/tasks/workitems/job-101f51bdea810a457fef-QC/job-1/nf-02b3c0b0a2d436eb29a216b10ec57dd0/wd/reformatted_identifiersn02wwxff_decompressed_ev4mllp8_ERR1713346_2 ): 28198167.0`

`Command error:`
  `ERROR: Unable to write file: /mnt/batch/tasks/workitems/job-101f51bdea810a457fef-QC/job-1/nf-02b3c0b0a2d436eb29a216b10ec57dd0/wd/reformatted_identifierskxgtnfmc_decompressed_7533av6e_ERR1713346_1`

`Work dir:`
  `az://orange/02/b3c0b0a2d436eb29a216b10ec57dd0`

`Tip: view the complete command output by changing to the process work dir and entering the command `cat .command.out``

 `-- Check '.nextflow.log' file for details`
`Oops .. something went wrong`
`WARN: Killing running tasks (1)`
`WARN: Graphviz is required to render the execution DAG in the given format -- See http://www.graphviz.org for more info.`