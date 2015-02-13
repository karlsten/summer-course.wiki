# How to use fasta_analyzer

Fasta_analyzer is a script used for analyzing sequences in fasta format. Functions include calculating the length, GC content and N's of each read as well as creating several different plots and histograms to visualize the data.

## Usage: 
fasta_analyzer.py [-h] [-hd] [-l] [-gc] [-n] [-lg] [-cg] [-cl] [-ch] [-lh] infile [coverage]

### infile: 
To run the program, a fasta file needs to be provided. This is the only mandatory argument. 

### coverage: 
The user has the option to provide a file containing coverage data. The coverage data must be tab delimited on the format "'contigname'\t'coverage", like this:

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_covfile_zpse917875a.png)

The contig name must be the same as in the fasta file. For example, if the name of the first contig in the fasta file is "contig_1", then the name of the contig in the coverage file cannot be "contig1" but has to be "contig_1". 

### -h, --help
Shows a help message with some brief information and the available arguments, then exits the program. 

### -hd, --header
Prints the name of the sequences.

### -l, --length
Prints the length in nucleotides of each sequence. 

### -gc, --gccontent
Prints the GC content percentage of each sequence.

### -n, --ncontent
Prints the number of N's in each sequence.

### -lg, --lengcplot
Plots GC content against length in a scatter plot. The length, GC content, number of N's and coverage are displayed in the plot when a data point is chosen.

### -cg, --covgcplot
Plots GC content against coverage in a scatter plot. Three different colors on the data points indicate the length of the sequence (\<10, 10-100 or \>100 bp). The length, GC content, number of N's and coverage are displayed in the plot when a data point is chosen.

### -cl, --covlenplot
Plots coverage against length in a scatter plot. Three different colors on the data points indicate the GC content of the sequence (\<40, 40-55 or \>55 %). The length, GC content, number of N's and coverage are displayed in the plot when a data point is chosen.

### -ch, --covhistogram
Creates a histogram of sequence coverage. 

### -lh, --lenhistogram
Creates a histogram of sequence length.


## Graphs

All of the plots and histograms have a set of buttons:

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_graphbuttons_zps244cf3da.png)

These buttons can be used to examine the graph and save it to a computer.

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button1_zpsb6226d4f.png) : All changes caused by using the graphs buttons are reset. 

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button2_zps6d4fcb38.png) : Undo and redo changes made by using the graph buttons. 

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button3_zps2a1d2181.png) : Move the plot area to better be able to see data points that might be hiding behing plot legends or text. To continue clicking on data points after using the move button, click the move button once more to deactivate it. 

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button4_zpsc21678d5.png) : Zoom. Allows the user to draw a rectangle in the graph to zoom in on. To go back to clicking data points, click the zoom button once more to deactivate it. 

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button5_zpsf3cc6dec.png) : Click to adjust the size of the subplot (plot space) inside the figure window. 

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/man_button6_zpsc138b76c.png) : Save graph.



Individual contigs can be highlighted in the plot, as shown in the picture below:

![](http://i1381.photobucket.com/albums/ah217/sandra_karlsten/photobucket_ctrl_zpsii7rlmaf.png)

To remove the highlighting and the text describing that contig, press 'Ctrl'.
It is possible to save the plot as an image file either with or without the highlighting. 