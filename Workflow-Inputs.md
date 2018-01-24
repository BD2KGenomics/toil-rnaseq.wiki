The Toil RNA-seq workflow requires input files in order to run. These files are hosted by both UC Santa Cruz and Synapse. Inputs were built using Gencode v23 and HG38 (see [Methods](https://github.com/BD2KGenomics/toil-rnaseq/wiki/Methods)).

## Direct Links

### Workflow Inputs
- [Kallisto](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/kallisto_hg38.idx) (2.4G)
- [STAR](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/starIndex_hg38_no_alt.tar.gz) (25G)
- [RSEM](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/rsem_ref_hg38_no_alt.tar.gz) (1G)
- [Hera](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/hera-index.tar.gz) (2.2G)

### Test Data
Example RNA-seq data and inputs that will run on a laptop.

- [Read 1 Fastq](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/test-inputs/TEST_R1.fastq.gz) (226K)
- [Read 2 Fastq](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/test-inputs/TEST_R2.fastq.gz) (226K)
- [Test BAM](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/test-inputs/chr6.test.bam) (1.5M)
- [RSEM (small)](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/test-inputs/rsem_ref_chr6.tar.gz) (8.8M)
- [STAR (smaller)](http://hgwdev.soe.ucsc.edu/~jtvivian/toil-rnaseq-inputs/test-inputs/starIndex_chr6.tar.gz) (2G)

## Synapse
* Register for a [Synapse account](https://www.synapse.org/#!RegisterAccount:0)
* Either download the samples from the [website GUI](https://www.synapse.org/#!Synapse:syn5886029) or use the Python API
* `pip install synapseclient`
* `python`
    * `import synapseclient`
    * `syn = synapseclient.Synapse()`
    * `syn.login('foo@bar.com', 'password')`
    * Get the RSEM reference (1 GB)
        * `syn.get('syn5889216', downloadLocation='.')`
    * Get the Kallisto index (2 GB)
        * `syn.get('syn5886142', downloadLocation='.')`
    * Get the STAR index (25 GB)
        * `syn.get('syn5886182', downloadLocation='.')`
    * Get the Hera index (2 GB)
        * `syn.get('syn11678373', downloadLocation='.')`

#### Test Inputs

* `python`
    * Get the sample (500 KB)
        * `syn.get('syn9924961', downloadLocation='.')`
        * `syn.get('syn9924962', downloadLocation='.')`
    * Get the small RSEM reference (8 MB)
        * `syn.get('syn9772189', downloadLocation='.')`
    * Get the small STAR reference (2 GB)
        * `syn.get('syn9772190', downloadLocation='.')`
    * Get the Kallisto reference (1 GB, same as regular input)
        * `syn.get('syn5886142', downloadLocation='.')`

When running the pipeline, set the `CI` option in the config to `true`, so that it requests an appropriate amount of memory when running STAR.

## Other Samples

Sample tarballs containing fastq pairs can be passed via the command line option `--samples`. 
Alternatively, many samples can be placed in a manifest file created by using the 
`toil-rnaseq --generate-manifest` option. 
All samples and inputs must be submitted as URLs with support for the following schemas: 
`http://`, `file://`, `s3://`, `ftp://`.

Samples consisting of tarballs with fastq files inside should follow the file name convention of ending in an 
R1/R2 or \_1/\_2 followed by `.fastq.gz`, `.fastq`, `.fq.gz` or `.fq.`. 