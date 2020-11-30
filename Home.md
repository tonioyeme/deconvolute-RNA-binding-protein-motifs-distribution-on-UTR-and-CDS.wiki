Welcome to the deconvolute-RNA-binding-protein-motifs-distribution-on-UTR-and-CDS wiki!

Principle: Because each region of each gene is not the same length, it is necessary to normalize the length of different regions of reads. For the 3'UTR, CDS and 5'UTR of the reference genome, set independent coordinates for normalization, and then map the bed or bam file back, and finally draw the plotprofile. After reading the paper and multi-party comparison, the above requirements can be achieved including the R package Guitar (for MeRIP-Seq, BS-Seq, general RNA-Seq and etc.)



process:
1. Installation of R package
This R package is published on the bioconductor website (a powerful open source software resource website), and the installation process is different from the installation of general R packages.
Run R


>source("https://bioconductor.org/biocLite.R")
>biocLite("Guitar")




Check the package installation and documentation after installation
>browseVignettes("Guitar")



2. Download the genome file
>library (Guitar)
To generate a TxDb object containing gene annotation information, you can use the following code to directly obtain the gene annotation file from UCSC. In the example, mm10 is selected



>txdb <- makeTxDbFromUCSC(genome="mm10")
Download the knownGene table ... OK
Download the knownToLocusLink table ... OK
Extract the 'transcripts' data frame ... OK
Extract the 'splicings' data frame ... OK
Download and preprocess the 'chrominfo' data frame ... OK
Prepare the 'metadata' data frame ... OK
Make the TxDb object ... OK



3. Create coords, where the coords are named Guitar coordinates
>gc_txdb <- makeGuitarCoordsFromTxDb(txdb, noBins = 20)
[1] "total 63759 transcripts extracted ..."
[1] "total 49758 transcripts left after ambiguity filter ..."
[1] "total 19295 mRNAs left after component length filter ..."
[1] "total 7695 ncRNAs left after ncRNA length filter ..."
[1] "Building Guitar Coordinates. It may take a few minutes ..."
[1] "Guitar Coordinates Built ..."


4. Load the bed and bam files to be processed
>bedrange <- import.bed(bed)# bed imported as GRange
>bamalignment <- readGAlignments(bam) #bam imported as GRangelist
>feature_mm10 <- list(bedrange,bamalignment)
>names(feature_mm10) <- c("bedrange","bamalignment")


5. Generate plot based on the files generated in the first two steps
>GuitarPlot(gfeatures=feature_mm10,GuitarCoordsFromTxDb = gc_txdb,saveToPDFprefix = "example")
[1] "Using provided Guitar Coordinates"
[1] "resolving ambiguious features ..."
[1] "Figures saved into example_Guitar.pdf ..."


reference
https://www.hindawi.com/journals/bmri/2016/8367534/
http://bioconductor.org/packages/release/bioc/html/Guitar.html



