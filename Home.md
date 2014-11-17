Welcome to the ***MetaFast*** wiki!

Fast metagenome analysis toolkit, version 0.1.0.

Description
-----------
***MetaFast*** --- FAST METAgenome analysis toolkit --- is a software for calculating different statistics of metagenome sequences and building the distance matrix between them.

Last stable release can be downloaded at <http://github.com/ulyantsev/metafast/releases>. You need only `metafast.sh` to run metafast on Linux (don't forget `chmod a+x metafast.sh`), and `metafast.bat` on Windows OS. 

### Input files
***MetaFast*** accepts input sequence files of *fastq* and *fasta* formats. Input files can also be compressed with *gzip* of *bzip2*.

### Examples
`metafast.sh -i sample_1.fastq sample_2.fastq` --- runs ***metafast*** on Linux on two samples with reads in *sample_1.fastq* and *sample_2.fastq* and default parameters.

`metafast.sh -m 4G -k 7 -b 0 -l 8 -b1 3 -i test_data/tinytest_A.fastq test_data/tinytest_B.fastq` --- runs ***metafast*** on Linux on two samples with reads in *tinytest_A.fastq* and *tinytest_B.fastq*. <br/>
`-m 14G` --- using 4 Gb of memory;<br/>
`-k 7` --- use k-mer size of 7 nucleotides;<br/>
`-b 0` --- maximal frequency for a k-mer to be assumed erroneous is 0 (all k-mers are good);<br/>
`-l 8` --- only sequences with at least 8 nucleotides will be added to a component;<br/>
`-b1 3` --- minimum component size is 3 different k-mers.

### Output
The last example command will run ***metafast***, and after it finished working directory will contain next results:

* `workDir/matrices/dist_matrix_<date>_<time>.txt` --- Distance matrix between samples (based on [Bray–Curtis dissimilarity](http://en.wikipedia.org/wiki/Bray%E2%80%93Curtis_dissimilarity));
* `workDir/kmer-counter-many/stats/<in_file>.stat.txt` --- k-mers frequency statistics;
* `workDir/components-cutter/components-stat-<b1>-<b2>.txt` --- extracted components statistics
* `workDir/features-calculator/vectors/<in_file>.vec` --- 


### Other

Usage:     metafast [&lt;Launch options&gt;] [<Input parameters>]
Tool:           matrix-builder
Description:    

Input parameters (all):
	-k, --k <arg>                           k-mer size (in nucleotides, maximum 31 due to realization details) (optional, default: 31)
	-i, --reads <args>                      list of reads files from single environment. FASTQ, BINQ, FASTA (MANDATORY)
	-b, --maximal-bad-frequency <arg>       maximal frequency for a k-mer to be assumed erroneous (optional, default: 1)
	-l, --min-seq-len <arg>                 minimum sequence length to be added to a component (in nucleotides) (optional, default: 100)
	--matrix-file <arg>                     resulting distance matrix file (optional, default: <workDir>/matrices/dist_matrix_<date>_<time>.txt)
	--stats-dir <arg>                       Directory with statistics (optional, default: workDir/kmer-counter-many/stats)
	-bp, --bottom-cut-percent <arg>         k-mers percent to be assumed erroneous while building sequences in seq-builder (if specified, --maximal-bad-frequency wouldn't be used in seq-builder) (optional)
	-b1, --min-component-size <arg>         minimum component size in component-cutter (in k-mers) (optional, default: 1000)
	-b2, --max-component-size <arg>         maximum component size in component-cutter (in k-mers) (optional, default: 10000)
	-wn, --without-names                    do not print matrix row and column names (as given file names) (optional)

Launch options (all):
	-ts, --tools                            print available tools (optional)
	-t, --tool <arg>                        set certain tool to run (optional, default: matrix-builder)
	-m, --memory <arg>                      memory to use (optional, default: 95% of free memory on Linux, 90% of free memory on Windows)
	-p, --available-processors <arg>        available processors (optional, default: all (6))
	-w, --work-dir <arg>                    working directory (optional, default: workDir)
	-c, --continue                          continue the previous run in working directory (there is no need to set other input parameters) (optional)
	-s, --start <arg>                       first force run stage (with rewriting old results) (optional)
	-f, --finish <arg>                      finishing stage (optional)
	-ea, --enable-assertions                enable assertions (optional, default: assertions disabled)
	-v, --verbose                           enable debug output (optional)
	-h, --help                              print short help message (optional)
	-ha, --help-all                         print full help message (optional)


