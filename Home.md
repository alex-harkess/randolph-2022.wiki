# Assembling nanopore reads

### How do we assemble a genome?

<img width="743" alt="image" src="https://user-images.githubusercontent.com/101298570/157557705-185e1f30-71a7-4235-a2a6-2cf4ebdd8013.png">

### Exercise 1: What does raw data look like? 

First, let's look at the raw output from our sequencing run. We are looking at two major metrics: output (in Gigabases and read number) and read length distribution (in kilobases).

Raw data for nanopore sequencing is in a format called FASTQ. Every piece of DNA that was sequenced receives 4 lines of data.
![image](https://user-images.githubusercontent.com/101298570/157558614-b285d145-90a7-414b-b52c-ef0fe356c461.png)

Check out some of the raw data yourself! 

[https://raw.githubusercontent.com/alex-harkess/randolph-2022/main/rawDuckweedNano.subset.fastq](https://raw.githubusercontent.com/alex-harkess/randolph-2022/main/rawDuckweedNano.subset.fastq)

### Exercise 2: Different kinds of plant genomes
QUESTION: Is the nuclear genome the ONLY genome that a plant has? 

I found the chloroplast genome in our dataset already. 
https://github.com/alex-harkess/randolph-2022/blob/main/unknown_chloroplast.fasta

But its just a sequence right now. How do we find the genes and annotate it? There are lots of tools we can use! Here's an example from a Salix (willow) species: 

![image](https://user-images.githubusercontent.com/101298570/157604094-2926d24e-6c5a-4c48-8ee8-712cb8cbbb13.png)


Let's try GeSEQ: https://chlorobox.mpimp-golm.mpg.de/geseq.html
-Upload the "unknown_chloroplast.fasta" file to GEseq. Select "Circular" and "land plants". Then press submit! 


### Exercise 3: What species did we sequence? 

I hope we sequenced the right species...how do we figure that out? Every organism that is sequenced and published should be deposited in a large database when you publish the science. We can use a tool called BLAST (Basic Local Alignment and Search Tool), which is kind of like google for genomics. We can input a sequence (a "query"), and search it against every other genome ever sequenced. 

Let's go to NCBI BLAST together. 
NCBI BLAST: https://blast.ncbi.nlm.nih.gov/Blast.cgi

We'll use BLASTN (nucleotide blast). Paste in a big chunk of the unknown chloroplast into the query box: 
<img width="496" alt="image" src="https://user-images.githubusercontent.com/101298570/157607824-26a19ea7-22ea-4769-8666-16fc9d0cff55.png">

Then select "somewhat similar sequences"
<img width="544" alt="image" src="https://user-images.githubusercontent.com/101298570/157607874-0792f791-4487-46c3-87c8-2357c3cf4646.png">

Press submit, then wait a couple minutes. 


### Exercise 4: Let's assemble a genome! 

We'll use an overlap-layout-consensus assembler to put this genome together. We will use a program called [miniasm](https://github.com/lh3/miniasm). Miniasm is already installed on each of your computers. 

Step 1: Download the raw reads: https://drive.google.com/open?id=1C34IBb12gAUDKKRixD8gJqueOeDODjqL&authuser=aharkess%40hudsonalpha.org&usp=drive_fs

Step 2: Download the overlaps: https://www.dropbox.com/s/tg3chdy3w4z8tye/reads.paf.gz?dl=1

Step 3: Run miniasm. 

`miniasm/miniasm -f rawDuckweedNano.fastq.gz reads.paf.gz > reads.gfa`

Then convert the .gfa file to .fasta

`awk '/^S/{print ">"$2"\n"$3}' reads.gfa | fold > duckweed.fasta`
