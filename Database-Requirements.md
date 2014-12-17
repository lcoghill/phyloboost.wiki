<a name="general"></a>
#### General List
In order to run the entire pipeline you'll need several different sources of additional data and specific methods of accessing that data. Everything you need to get setup is outlined below. When all said and done this part can require a significant amount of free disk space (~30 GB or more) so make sure you have that free before getting started. 

1. phylota db in mysql
1. copy of ncbi nt fasta dump in blast format
1. gi_taxid dump from NCBI in sqlite format
1. repbase (used if you want to try and filter transposable elements)

<a name="linux"></a>
#### Linux Installation Guide
###### Install Required Software
```
sudo apt-get install mysql-server
sudo apt-get install ncbi-blast+
sudo apt-get install sqlite3 libsqlite3-dev
```
######Setup and Prime the MySQL Database
This stage requires ~ 6GB of space when it's complete. Download and rebuild all of the Phylota DB SQL parts:
```
wget http://phylota.net/pb/Download/184/*
cat pb.bu.rel184.4.10.2012.part* > phylota_db.sql
```
Prime MySQL:
```
mysql -uUSER -pPASS
mysql> CREATE DATABASE phylota;
mysql> use phylota;
mysql> source phylota_db.sql
```
######Setup and Build NCBI NT Blast Database
In order to setup a local blast db you'll need to download the nt database in fasta format. I have a [simple shell script](https://github.com/lcoghill/phyloboost/blob/master/tools/build-phyloboost-blastdb.sh) in the /tools directory that should download and build the blast database with the correct settings for you. It's quite a large file, and when down will need about 20GB of free space. After you download the script, change the permissions and run it with:
```
chmod +x build-phyloboost-blastdb.sh 
./build-phyloboost-blastdb.sh
```
There is a prebuilt copy available for download [here](http://goo.gl/zp6h8V) for the current phyloboost version.

######Setup and Prime SQLite3 Database
The last primary step is the NCBI GI -> TAXID csv dump (~6GB) in sqlite3 format for fast and easy renaming of the sequences in the clusters. Later parts of the pipeline need to know the Taxid of the sequences, and it's faster and easier to just change the sequence id for each sequence early on using a direct source like this instead of making repetitive Entrez calls. 
You'll need to download the gi_taxid_nucl.zip file:
```
wget ftp://ftp.ncbi.nih.gov/pub/taxonomy/gi_taxid_nucl.zip
```
Then you'll need to create and prime the sqllite3 database with the csv file:
```
sqlite3 gi_taxid_nucl.db
sqlite> create table gi_to_ti (gi integer primary key, ti integer index);
sqlite> create index ti on gi_to_ti (ti);
sqlite> .separator "\t"
sqlite> .import gi_taxid_nucl.dmp gi_to_ti
sqlite> .quit
```
If you prefer, there is a prebuilt copy available for download [here](http://goo.gl/0fWq7T) for the current phyloboost version.

<a name="mac"></a>
#### Mac OS X Installation Guide

######Setup and Prime the MySQL Database
######Setup and Build NCBI NT Blast Database
######Setup and Prime SQLite3 Database