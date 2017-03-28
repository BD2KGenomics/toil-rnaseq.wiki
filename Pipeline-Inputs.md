The CGL RNA-seq pipeline requires input files in order to run. These files are hosted on Synapse and can 
be downloaded after creating an account which takes about 1 minute and is free. 

* Register for a [Synapse account](https://www.synapse.org/#!RegisterAccount:0)
* Either download the samples from the [website GUI](https://www.synapse.org/#!Synapse:syn5886029) or use the Python API
* `pip install synapseclient`
* `python`
    * `import synapseclient`
    * `syn = synapseclient.Synapse()`
    * `syn.login('foo@bar.com', 'password')`
    * Get the RSEM reference (1 G)
        * `syn.get('syn5889216', downloadLocation='.')`
    * Get the Kallisto index (2 G)
        * `syn.get('syn5886142', downloadLocation='.')`
    * Get the STAR index (25 G)
        * `syn.get('syn5886182', downloadLocation='.')`
        
# RNA-seq Samples

## Test Sample
If you want an example sample to run through the pipeline, you can obtain a very small test sample [here](https://www.synapse.org/#!Synapse:syn8534857) or through the Synapse API: `syn.get('syn8534857', downloadLocation='.')`

 **CutAdapt** *must* be disabled for this sample or else the pipeline will fail.

## Other Samples

Sample tarballs containing fastq pairs can be passed via the command line option `--samples`. 
Alternatively, many samples can be placed in a manifest file created by using the 
`toil-rnaseq --generate-manifest` option. 
All samples and inputs must be submitted as URLs with support for the following schemas: 
`http://`, `file://`, `s3://`, `ftp://`.

Samples consisting of tarballs with fastq files inside should follow the file name convention of ending in an 
R1/R2 or \_1/\_2 followed by `.fastq.gz`, `.fastq`, `.fq.gz` or `.fq.`. 