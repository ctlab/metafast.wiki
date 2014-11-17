Welcome to the metafast wiki!

Fast metagenome analysis toolkit, version 0.1.0.

Usage:     metafast [<Launch options>] [<Input parameters>]
Tool:           matrix-builder
Description:    Builds the distance matrix for input sequences/kmers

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


