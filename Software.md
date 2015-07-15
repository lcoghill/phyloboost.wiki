<a name="software"></a>
#### General Requirements

* [Python 2.7](http://www.python.org)
* [Numpy](http://www.numpy.org)
* [Sci-py](http://www.scipy.org)
* [Matplotlib]()
* [Biopython](http://www.biopython.org/wiki/Main_Page)
* [IVY](http://www.reelab.net/home/software/ivy/)
* [Muscle](http://www.drive5.com/muscle/)
* [RAxML](http://sco.h-its.org/exelixis/web/software/raxml/index.html)
* [BLAST+](http://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
* [vsearch](https://github.com/torognes/vsearch)
* [Git](https://git-scm.com/)
* [Graph-tool](http://graph-tool.skewed.de/)

***
<a name="linux"></a>
#### Linux Install Guide

These steps will show you how to get the needed requirements installed for a Debian / Ubuntu based Linux distribution.
* Python 2.7
<pre>$ sudo apt-get install python python-setuptools python-dev</pre>
* Git
<pre>$ sudo apt-get install git</pre>
* Numpy
<pre>$ sudo apt-get install numpy</pre>
* Sci-py
<pre>$ sudo apt-get install scipy</pre>
* Matplotlib
<pre>$ sudo apt-get install python-matplotlib</pre>
* Biopython
<pre>$ sudo apt-get install python-biopython python-biopython-doc</pre>
* MUSCLE
<pre>$ sudo apt-get install muscle</pre>
* RAxML
<pre>$ sudo apt-get install raxml</pre>
* Blast+
<pre>$ sudo apt-get install ncbi-blast+</pre>
* IVY
<pre>
$ git clone https://github.com/rhr/ivy
$ cd ivy
$ sudo python setup.py install
</pre>
* VSEARCH
<pre>
cd ~
mkdir -p bin
cd ./bin/
wget https://github.com/torognes/vsearch/releases/download/v1.1.3/vsearch-1.1.3-linux-x86_64
ln -s vsearch-1.1.3-linux-x86_64 vsearch
<pre>


***

<a name="mac"></a>
#### Mac OS X Install Guide
These steps will show you how to get the needed software dependencies installed for Mac OS X. It can be a little tricky on OS X. MacOS X does not include integrated package management with automated dependency tracking, which means that the dependencies would have to be installed individually by hand. Instead we strongly recommend using a third-party package management system like [MacPorts](http://www.macports.org/).

* XCode
<pre>Install from the [MacApp Store](http://itunes.apple.com/us/app/xcode/id497799835)</pre>
* MacPorts
<pre>Install the correct [Package](https://www.macports.org/install.php) for your system.
$ sudo port selfupdate</pre>
* Python 2.7
<pre>$ sudo port install python27
$ port select --set python python27</pre>
* Git
<pre>Download and install the latest [Git package](http://git-scm.com/download/mac)</pre>
* Numpy
<pre>$ sudo port py27-numpy</pre>
* Sci-py
<pre>$ sudo port py27-scipy</pre>
* Matplotlib
<pre>$ sudo port py27-matplotlib</pre> 
* Biopython
<pre>$ sudo port py27-biopython</pre>
* MUSCLE
<pre>Download [MUSCLE](http://www.drive5.com/muscle/downloads.htm) to a location of your choosing.
$ tar -xvf muscle3.8.31_i86darwin64.tar.gz
$ nano ~/.profile
$ export PATH=/Users/YourName/muscle3.8.31_i86darwin64/bin:${PATH}
Add MUSCLE to your path so the python wrappers can find it.
</pre>
* RAxML
<pre>$ sudo port install raxml</pre>
* Blast+
<pre>Download Blast+ from NCBI.
$ tar -xvf blast-2.2.22-universal-macosx.tar.gz
$ mv blast-2.2.22 ~/
$ nano ~/.profile
$ export PATH=/Users/YourName/blast-2.2.22/bin:${PATH}
</pre>
* IVY
<pre>
$ git clone https://github.com/rhr/ivy
$ cd ivy
$ sudo python setup.py install
</pre>
* VSEARCH
<pre>
Download [https://github.com/torognes/vsearch/blob/master/bin/vsearch-1.1.3-osx-x86_64](https://github.com/torognes/vsearch/blob/master/bin/vsearch-1.1.3-osx-x86_64)