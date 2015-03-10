Welcome to the ***MetaFast*** wiki!

Fast metagenome analysis toolkit, version 0.1.0.

Authors:
* **Software:** *Sergey Kazakov* and *Vladimir Ulyantsev*, ITMO University, Saint-Petersburg.
* **Testing:** *Veronika Dubinkina* and *Alexandr Tyakht*, SRI of Physical-Chemical Medicine, Moscow.
* **Idea, supervisor:** *Dmitry Alexeev*, SRI of Physical-Chemical Medicine, Moscow.


Description
-----------
***MetaFast*** — METAgenome FAST analysis toolkit — is a software for calculating different statistics of metagenome sequences and building the distance matrix between them.

Last stable release can be downloaded from <http://github.com/ctlab/metafast/releases>.<br/>
To run metafast on *Linux* or *Mac OS* download and run `metafast.sh` (don't forget `chmod a+x metafast.sh`).<br/>
To run on *Windows* download and run `metafast.bat`.<br/>
To run on other platforms with preinstalled Java you can use `metafast.jar` and run via command `java -jar metafast.jar`.


### Input files
***MetaFast*** accepts input sequence files of *fastq* and *fasta* formats. Input files can also be compressed with *gzip* of *bzip2*.

### Examples
To run ***metafast*** with default parameters on Linux on two samples with reads in *sample_1.fastq* and *sample_2.fastq*:
~~~
metafast.sh -i sample_1.fastq sample_2.fastq
~~~ 

To run ***metafast*** with default parameters on Linux on all reads' files with extension *.fastq* in *data* directory:
~~~
metafast.sh -i data/*.fastq
~~~


To run ***metafast*** on hand-made test with reads [tinytest_A.fastq](http://github.com/ctlab/metafast/raw/master/test_data/tinytest_A.fastq) and [tinytest_B.fastq](https://github.com/ctlab/metafast/raw/master/test_data/tinytest_B.fastq):
~~~
metafast.sh -m 1G -k 7 -b 0 -l 8 -b1 3 -i tinytest_A.fastq tinytest_B.fastq
~~~
Parameters' explanation:
`-m 1G` — using 1 GB of memory;<br/>
`-k 7` — use k-mer size of 7 nucleotides;<br/>
`-b 0` — maximal frequency for a k-mer to be assumed erroneous is 0 (all k-mers are good);<br/>
`-l 8` — only sequences with at least 8 nucleotides will be added to a component;<br/>
`-b1 3` — minimum component size is 3 different k-mers.

The distance matrix for this example will be saved in `workDir/matrices/dist_matrix_<date>_<time>.txt` in the current folder:
~~~
#       tinytest_A.vec  tinytest_B.vec
tinytest_A.vec  0.0     0.09090909090909091
tinytest_B.vec  0.09090909090909091     0.0
~~~
The matrix cell in row *i* and column *j* is a distance between *sample i* and *sample j*.


### Output
Once ***metafast*** has finished, working directory contains following results:

* `<work-dir>/matrices/dist_matrix_<date>_<time>.txt` — distance matrix between samples (based on [Bray–Curtis dissimilarity](http://en.wikipedia.org/wiki/Bray%E2%80%93Curtis_dissimilarity)),  `matrix[i][j]` is a distance between *sample i* and *sample j*;
* `<work-dir>/kmer-counter-many/stats/<in_file>.stat.txt` — k-mers frequency statistics;
* `<work-dir>/components-cutter/components-stat-<b1>-<b2>.txt` — statistics of extracted components;
* `<work-dir>/features-calculator/vectors/<in_file>.vec` — characteristic vector for the input file *in_file* (number of k-mers in the input file from each extracted component).

WARNING! On next run in the same `<work-dir>` old distance matrix and k-mers frequency statistics will stay unchanged, but old components, components' statistics and characteristic vectors will be lost!

Running ***metafast***
----------------------

**Usage:**<br/>
&ensp;&ensp;&ensp;&ensp;`metafast.sh [<Launch options>] [<Input parameters>]`<br/>
&ensp;&ensp;&ensp;&ensp;`metafast.bat [<Launch options>] [<Input parameters>]`<br/>
&ensp;&ensp;&ensp;&ensp;`java -jar metafast.jar [<Launch options>] [<Input parameters>]`<br/>



Input parameters:
* **-i, --reads &lt;files&gt;**<br/>
List of reads files from single environment. FASTQ, BINQ, FASTA files are acceptable, gzip- and bzip2-compressed files are allowed too. Files can be set by bash regexp such as "%/dir/*" or "\`cat filelist.txt\`"
* **-k, --k &lt;arg&gt;**<br/>
K-mer size (in nucleotides, maximum 31 due to realization details). The default value is 31 nucleotide.
* **-b, --maximal-bad-frequency &lt;arg&gt;**<br/>
Maximal frequency for a k-mer to be assumed erroneous. The default value is 1 k-mer.
* **-l, --min-seq-len &lt;arg&gt;**<br/>
Minimum sequence length to be added to a component (in nucleotides). The default value is 100 nucleotides.
* **--matrix-file &lt;arg&gt;**<br/>
Resulting distance matrix file. The default value is *&lt;work-dir&gt;/matrices/dist_matrix_&lt;date&gt;_&lt;time&gt;.txt*.
* **--stats-dir &lt;arg&gt;**<br/>
Directory with statistics for kmers. The default value is *&lt;work-dir&gt;/kmer-counter-many/stats*.
* **-bp, --bottom-cut-percent &lt;arg&gt;**<br/>
K-mers percent to be assumed erroneous while building sequences in seq-builder. If specified, --maximal-bad-frequency wouldn't be used in *sequence builder*.
* **-b1, --min-component-size &lt;arg&gt;**<br/>
Minimum component size in component-cutter (in k-mers). The default value is 1000 k-mers.
* **-b2, --max-component-size &lt;arg&gt;**<br/>
Maximum component size in component-cutter (in k-mers). The default value is 10000 k-mers.
* **-wn, --without-names**<br/>
Do not print matrix row and column names as given file names.

Launch options:
* **-ts, --tools**<br/>
Print available tools.
* **-t, --tool &lt;tool-name&gt;**<br/>
Set certain tool to run. Default tool to run is the *matrix-builder* tool.<br/>
NOTE. All input parameters defined above are parameters for the *matrix-builder* tool. Input parameters can be different for other tools. To see help for them run the command `metafast.sh -t <tool-name>`.
* **-m, --memory &lt;MEM&gt;**<br/>
Memory to use (values with suffix, for example: 1500M, 4G, etc.). By default *metafast* uses 95% of free memory on Linux and 90% of free memory on Windows.<br/>
WARNING! The parameter works only with `metafast.sh` and `metafast.bat` scripts. Use `java -Xss24M -Xmx<MEM> -Xms<MEM> -jar metafast.jar` when you are using `metafast.jar`.
* **-p, --available-processors &lt;arg&gt;**<br/>
Available processors. By default *metafast* uses all processors in the computer.
* **-w, --work-dir &lt;arg&gt;**<br/>
Working directory. The default working directory is *workDir/* in the current directory.
* **-c, --continue**<br/>
Continue the previous run in working directory from last succeed stage. <br/>
NOTE. There is no need to set input parameters — they are loaded from &lt;work-dir&gt;, i.e. the command `metafast.sh -w <work-dir> -c` makes the *metafast* to continue the previous run, saved in &lt;work-dir&gt;.
* **-s, --start &lt;stage-name&gt;**<br/>
Try to continue the previous run, and rerun program from &lt;stage-name&gt; stage (with rewriting old results).
* **-f, --finish &lt;stage-name&gt;**<br/>
Stop after running &lt;stage-name&gt; stage.
* **-ea, --enable-assertions**<br/>
Enable assertions. If *metafast* works strange you can use this flag for additional checking during working process. By default assertions are disabled.<br/>
WARNING! The parameter works only with `metafast.sh` and `metafast.bat` scripts. Use `java -ea -jar metafast.jar` when you are using `metafast.jar`.
* **-v, --verbose**<br/>
Enable debug output.
* **-h, --help**<br/>
Print short help message.
* **-ha, --help-all**<br/>
Print full help message.

### System requirements
* **RAM:** *metafast* requires 2-2.5 times more memory than maximum size of processed uncompressed *fastq* file.
* **Hard disk space:** *metafast* requires 25-30% of total size of processed uncompressed *fastq* files.
* **Software:** *Java Runtime Environment* 1.6 or higher is required for running *metafast* (nowadays almost any computer already has such software).
