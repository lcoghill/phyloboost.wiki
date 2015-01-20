<a name="clusters"></a>
####Reconstruct Clusters
The first step is the reconstruct the sequence clusters from the downloaded phylota tree set. This script assumes you have two data sources available. The first is a [MySQL](http://www.mysql.com/) database that contains the [phylota dataset](http://phylota.net/pb/Download/). The second is the [phylota tree set](http://phylota.net/pb/Download/pb.dmp.maximalnr.trees.184.gz). Please see [this page](https://github.com/lcoghill/phyloboost/wiki/database-requirements) if you haven't set up these data sources yet. After those are present you just need to open up the script and set a few variables: 

* input_file = "**Name and Location of Phylota Tree File**"
* out_dir = "**Location where the cluster files will be stored**"
* db_host = "**host of mysql database. almost always 'localhost'**"
* db_user = "**username for database**"
* db_password = "**password for database**"
* db_database = "**name of the database we are accessing. probably 'phylota'**"

After these are set, just run the script:

```
python build-clusters.py
```

Assuming everything is setup, you should start seeing output like: 

```
Sequences for tree 22136 successfully written to clusters/ti1028384_ci67.fasta.
```

 
<a name="augment"></a>
####Augment / Extend Clusters
This script performs an all-against-all blast search of a given cluster of sequences against a local copy of the [nt blast database](ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/) using Megablast. If you need help creating a local blast database see [this script](https://github.com/lcoghill/phyloboost/blob/master/tools/build-phyloboost-blastdb.sh). It will return a new fasta file including up to 5000 unique hits of a 98% or greater similarity that are within a given threshold of the median length of the original sequence set. [Megablast](http://www.ncbi.nlm.nih.gov/blast/html/megablast.html) is used because the sequences within the clusters are expected to be of very high similarity, and we are only seeking to add any new sequences of equally high similarity that were not originally included. Additionally, it's significantly faster than a traditional blastn search of this size. You can tweak certain parameters such as evalue and length filter as variables easily. If you are comfortable editing Python code, all of the blast parameters can be tweaked in the subprocess call directly. As a more general rule, this is a useful script to blast a large number of fasta files against a local blast database and rebuild those files including the new unique results. This script supports parallel processing and will ask you when you begin how many simultaneous processes you would like to run. Be careful not to select more cores than are free on your system or performance will be significantly reduced.  

**Example:**
```
chmod +x build-phyloboost-blastdb.sh
./build-phyloboost-blastdb.sh
nano blast-search.py
```
You will need to set the following variables in the script before continuing:
* blast_db = "**Blast DB Location**"
* cluster_dir = "**Phylota Cluster Directory**"
* blast_files = "**Directory to Save Output**"
* e_value = **10**
* length_filter = **.50**

After these are set, execute the script:
```
python blast-search.py
Getting a list of FASTA files...
22165 files successfully found.

There are 24 cores on this system.
Number of cores to use(1): 8
Using 8.0 cores.
```
Assuming everything is setup correctly, you should start output to the terminal along the lines of: 
```
Blasting files ti27544_ci43.fas...
Cleaning results for file ti27544_ci43.tsv
Building expanded-fasta file ti27544_ci43.fas...
```
You will see this output for as many files as you have selected cores at once. This stage can take quite some time to run depending on the number of cores used and the amount of RAM in the system. Remember, you are blasting over 22,000 fasta files with an average of 10+ sequences against all of the nt dataset from Genbank. For example, running on a system with 12 cores, running at 1.6 Ghz per core with 48 GB of RAM this stage took about 20 days. 

At this point you will have a set of fasta files that contain all the sequences from the original phylota tree clusters, along with new sequences added from the blast search. You can use these in whatever analysis you would like. However, if you want to continue with the pipleline, you'll need to run:
```
python rename-fasta.py
```
This script renames the record ids of all records in the fasta from a format of *gi|XXXX* to *giXXXX_tiXXXX*. Including the NCBI taxid for each record here is necessary for some of the later scripts to avoid having to repeatedly search a database or Entrez for that information. After this is done, you can continue with the rest of the pipeline. Be warned though, the data is still not filtered for any sequences that may cause problems in comparative analysis like transposable elements, sequences of high genetic similarity but low taxonomic similarity etc. If you would like to attempt to filter the sequences for problems, please see the **optional** step of [Filtering the clusters](https://github.com/lcoghill/phyloboost/wiki/example/#clean) below. 

<a name="alignments"></a>
####Build Alignments
This script will read in all of the fasta files in a given directory, and then build DNA sequence alignments with those files using [Muscle](http://drive5.com/muscle/). You can (and should) tweak parameters such as the max iterations and the max number of trees per iteration in the script before running it. It will additionally create a second alignment file, where the alignments are filtered based on alignment column density. For example, if you set the filter density to 0.50, all columns in the entire alignment that have a "-" in more than 50% of the rows of the column will be removed. This is completely optional and can be turned off by setting the density value to 0. If you use this feature, the original alignments are retained in the specified alignment directory, and the reduced alignments are saved in the reduced alignment directory specified. 

Once all the variables are set, the script can be executed with:
```
python build-alignments.py
``` 
if it is working correctly, you will get periodic output from both the script and muscle that looks something like:
```
Aligning FASTA file ...ti216305_ci453.fas

MUSCLE v3.8.31 by Robert C. Edgar

http://www.drive5.com/muscle
This software is donated to the public domain.
Please cite: Edgar, R.C. Nucleic Acids Res 32(5), 1792-97.

ti216305_ci453 1483 seqs, max length 1123, av length 536
00:00:07 44 MB(2%) Iter 1 100.00% K-mer dist pass 1
00:00:07 44 MB(2%) Iter 1 100.00% K-mer dist pass 2
...
...
...
Removing bases with less than X.X density.
```
<a name="trees"></a>
####Build Trees

<a name="extract-convex"></a>
####Root / Extract Convex Subtrees

---

<a name="clean"></a>
####Clean / Filter Clusters

#####Check the fasta files for transposable elements
Transposable elements are dna sequences that can change their position within an organism's genome. This can lead to problems during comparative analysis. While identifying them is still an area of very active research, there are some basic steps we can take to try and minimize their influence on our data set for this process. The main goal is to just exclude any obvious TEs from the analysis. I've written a small set of tools that you can run against an entire directory of fasta files, identifying sequences with possible transpossable elements and remove them if you so desire. You can find the tools [here](https://github.com/lcoghill/transeeker/) with instructions on how to use them.

#####Check for taxonomically misidentified sequences 
Sequences that have very high genetic similarity, but have a taxonomic identification significantly distant from the rest of the cluster can be problematic in later stages of this pipeline, or in almost any comparative analysis for that matter. We often make comparisons to genbank / some taxonomy for our genetic data assuming the identification in our source taxonomy is correct. There are cases where a sequence will cluster based on similarity with for example a cluster of fungi sequences, but be submitted to genbank as an insect. It's helpful to remove these mislabeled sequences as there is no way to know for sure which part of the data (sequence or taxon label) is incorrect. Below is a simple set of instructions to help do this.  

#####Check the fasta files for cluster genome / locus similarity
Ideally for a comparative study we would like all sequences in our clusters, which are identified by similarity to be from the same locus. Minimally, we would like them to be from the same part of the genome (chloroplast, mitochondria, etc.). Below are some instructions, along with some scripts to help identify the locus and genome for all sequences in our files where that information is availabe in Genbank. They will flag potential mismatches so that you can either conservatively purge them, or examine them individually and make a better decision.