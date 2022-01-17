## Example of UMI-definition options

When running the whole analysis pipeline using `run_umierrorcorrect.py` or using `preprocess.py` the experimental setup needs to be defined using the parameters `-ul` for UMI length and `-sl` for spacer length.

If both `-r1` and `-r2` are specified the pipeline will assume paired end setup, otherwise single end setup.

Below gives four examples of experimental setups and the corresponding command line options. 

### Example 1, UMI on forward read

![Example 1](https://github.com/tobbeost/umierrorcorrect/blob/devel/doc/example1.png?raw=true)

```
-r1 read1.fastq.gz -r2 read2.fastq.gz -ul 12 -sl 6
```

### Example 2, UMI on reverse read

![Example 2](https://github.com/tobbeost/umierrorcorrect/blob/devel/doc/example2.png?raw=true)

```
-r1 read1.fastq.gz -r2 read2.fastq.gz -ul 10 -sl 8 -reverse
```

### Example 3, dual index

![Example 3](https://github.com/tobbeost/umierrorcorrect/blob/devel/doc/example3.png?raw=true)

```
-r1 read1.fastq.gz -r2 read2.fastq.gz -ul 6 -sl 3 -dual
```

### Example 4, single end

![Example 4](https://github.com/tobbeost/umierrorcorrect/blob/devel/doc/example4.png?raw=true)

``` 
-r1 read1.fastq.gz -ul 12 -sl 13
```