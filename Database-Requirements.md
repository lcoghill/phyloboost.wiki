<a name="general"></a>
#### General List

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
Download and rebuild all of the Phylota DB SQL parts:
```
wget http://phylota.net/pb/Download/184/*
cat pb.bu.rel184.4.10.2012.part* > phylota_db.sql
```
Setup and prime MySQL:
```
mysql -uUSER -pPASS
mysql> CREATE DATABASE phylota;
mysql> use phylota;
mysql> source phylota_db.sql
```
######Setup and Build NCBI NT Blast Database
In order to setup a local blast db you'll need to download the nt database in fasta format. I have a simple shell script in the /tools directory that should download and build the blast database with the correct settings for you. After you download the script, change the permissions and run it with:
```
chmod +x build-phyloboost-blastdb.sh 
./build-phyloboost-blastdb.sh
```
There is a prebuilt copy available for download [here]() for the current version.
######Setup and Prime SQLite3 Database

<a name="mac"></a>
#### Mac OS X Installation Guide

######Setup and Prime the MySQL Database
######Setup and Build NCBI NT Blast Database
######Setup and Prime SQLite3 Database