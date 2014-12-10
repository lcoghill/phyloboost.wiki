<a name="clusters"></a>
####Reconstruct Clusters
The first step is the reconstruct the sequence clusters from the downloaded phylota tree set. This script assumes you have two data sources available. The first is a MySQL database that contains the phylota dataset. The second is the phylota tree set. After those are present you just need to open up the script and set a few variables: 

<code>
input_file = "Name and Location of Phylota Tree File"

out_dir = "Location where the cluster files will be stored"

db_host = "host of mysql database. almost always 'localhost'"

db_user = "username for database"

db_password = "password for database"

db_database = "name of the database we are accessing. probably 'phylota'"
</code>

After these are set, just run the script:

```python build-clusters.py```

Assuming everything is setup, you should start seeing output like: 

```Sequences for tree 22136 successfully written to clusters/ti1028384_ci67.fasta.```

 
<a name="augment"></a>
####Augment / Extend Clusters

<a name="clean"></a>
####Clean / Filter Clusters

<a name="alignments"></a>
####Build Alignments

<a name="trees"></a>
####Build Trees

<a name="extract-convex"></a>
####Root / Extract Convex Subtrees