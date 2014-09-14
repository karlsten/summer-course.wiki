# Modifying fasta_analyzer


Fasta_analyzer has a few lines where parameters determine the output of the script. These parameters are set to a default value that suits the script and the test data well. But it might not be the optimal settings for every user and every data set. This guide will point out some parameters that can be changed to alter the representation of the data.



## Change the number of decimals for the GC content
In line 170, the "1" represents the number of decimals of the GC content. While one decimal might be enough for the purposes of this script, the user can choose to change the number of decimals.



## Change the picking area in scatter plot functions
In line 281, 346 and 423, the picker value 0.5 represents the precision needed when picking a data point in a plot. This value can be increased or decreased to suit the users needs. A higher value will cause the picking area to be larger and thereby detect data points located on a further distance from the click. A smaller value will make this area smaller and thus require more precision when clicking a data point. 
The default value of 0.5 causes the area to have approximately the same area as a data point in the scatter plot, which should be suitable for most users. However, if the user experience any problems related to the size of the picking area, such as the unintended picking of two adjacent points, this value can be changed. Any problems related to this could usually also be solved by zooming in on the data point in the plot.



## Change plot text location
In line 262, 328 and 404, the first two values in the parenthesis represent the position of the contig information in the plot area. This may thus be changed to change the position of the text. The values can range from 0 to 1. The first value determines the position of the text along the horizontal edges of the plot area and the second value determines the position along the vertical edges. 
The default values 0.8 and 0.15 places the text far to the right and close to the bottom. For data sets with for example very long contig names, or many decimals of the GC content, the user might want to move the text slightly to the left by decreasing the first value (0.8). Otherwise, the text might stretch outside the plot area, making it harder to read. 



## Change histogram bins
In line 451 and 472, the values for the logspace function may be changed to provide a better view of the data. The logspace function makes sure the bins are of the same width when plotted on a logarithmic x-axis. The values provided to the logspace function determines further properties of the bins. 
The first value, 0.1, determines where the x-axis starts, at 10^0.1. The second value 7, determines that the x-axis range to 10^7. The third value determines the number of bins and thus the resolution of the histogram. All of these values can be changed to better suit the user's data. Please note that the third value determines the number of bins but is not equal to the number of bins, but rather to the number of boundaries. In other words, what the np.logspace function says is "create a space between 10^0.1 and 10^7, and divide it into bins using 200 boundaries so that each bin is of equal width when viewed against a logarithmic x-axis". The number of bins will be one less than the number of boundaries since every bin is contained between two boundaries.