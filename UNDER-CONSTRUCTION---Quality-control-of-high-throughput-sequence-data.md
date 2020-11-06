# Quality control of high-throughput sequence data

## Preparing for the exercise

The raw FASTQ files you'll be using in today's exercises can be found in <`PATH/TO/FILES`>.  
We'll also need to load a few module files, so that the programs you'll be using are more easily accessible:  
`module load FastQC/v0.11.8 Anaconda3/v2019.10`

## Assessing the raw data

1. Inspect the first few lines of your FASTQ files with `less`/`head`/`zless`.
    * Does the format of the files look as you expect?

2. Run FastQC on your FASTQ files.
    * _Hint_ - the basic form of the command, found at `fastqc --help`, should be sufficient.

3. Explore the FastQC report (`firefox *.html`) and note your observations. For example:  
    a. Does the **per base sequence quality** look acceptable?  
    b. Does the **per base sequence content** suggest any bias?  
    c. Do any **adapters** need removing?  

If Firefox is slow, `rsync` the files to your local computer and view them there.

4. Discuss your observations with another student or an instructor.

## Trimming the raw data

5. Run Cutadapt based on prior observations.
    * _Hint_ - run `cutadapt --help` to see how the command should be formatted.

The following commands may be helpful:  
  * `-q` sets the quality threshold for base trimming.  
  * The following commands affect only the forward (R1) reads. Use the Cutadapt help page to identify the equivalent reverse (R2) commands you need.  
    * `-u` defines the number of bases to hard trim from the 5' end of the forward reads.  
    * `-a` defines the sequence of the 3' adapter to remove from forward reads.  
      * _Hint_ - FastQC's Github page has [a list of the adapter sequences that FastQC looks for](https://github.com/golharam/FastQC/blob/master/Configuration/adapter_list.txt).
    * `-o` defines the output file names for trimmed forward reads.  

## Assessing the trimmed data

6. Re-run FastQC on the newly-trimmed files.

7. Explore the FastQC report, and check whether the data looks good compared to the first report.
    * _Hint_ - how many reads have been lost during quality control?

Are you happy with how your data looks?
* No - Try rerunning Cutadapt with some different parameters, generate some new FastQC files for the results, and see whether this looks any better.
* Yes - Excellent! You can either continue directly to [the Assembly section of the exercise](https://github.com/The-Bioinformatics-Group/Teaching/wiki/Genome-assembly-and-evaluation), or try out the alternative QC approach below.

## Optional - An alternative approach

As mentioned in the lecture, Trim Galore! is a wrapper script containing both Cutadapt and FastQC. While it does have some limitations in how it allows you to interact with these programs, you may find it better to work with than Cutadapt and FastQC separately - when multiple tools are available, it's worth trying them out to see which works best for you!

S1. Run `module load TrimGalore/v0.6.0`, then re-run the trimming using `trim_galore`, and compare.
* _Hint_ - run `trim_galore --help`

## **Next: [Genome assembly and evaluation](https://github.com/The-Bioinformatics-Group/Teaching/wiki/Genome-assembly-and-evaluation)**