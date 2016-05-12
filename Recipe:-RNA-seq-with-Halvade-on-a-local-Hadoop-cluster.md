# RNA-seq variant calling with Halvade on a local Hadoop cluster
## Step 1: Downloading the required data
### Dataset
The dataset used in this tutorial is taken from the encode project under the _SK-MEL-5_ experiment. We will create a directory to contain all Halvade related files first after which we download the two FASTQ files, available here:

    mkdir -p /home/<username>/halvade
    cd /home/<username>/halvade
    wget https://www.encodeproject.org/files/ENCFF005NLJ/@@download/ENCFF005NLJ.fastq.gz
    wget https://www.encodeproject.org/files/ENCFF635CQM/@@download/ENCFF635CQM.fastq.gz

### Halvade
Every Halvade release is available at [github](https://github.com/biointec/halvade/releases). Download and extract this archive, for version v1.2.0 do:

    wget https://github.com/biointec/halvade/releases/download/v1.2.0/Halvade_v1.2.0.tar.gz
    tar -xvf Halvade_v1.2.0.tar.gz

### Reference
The reference consists a FASTA file containing the human genome, an index and a dictionary file. We create a subdirectory to contain all reference files and then download the reference files:

    mkdir ref
    cd ref
    wget ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.fasta.gz
    wget ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.fasta.fai.gz
    wget ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/hg19/ucsc.hg19.dict.gz
    gunzip ucsc.hg19*.gz

For the BQSR step, GATK needs a dbSNP file which is available for download here:

    mkdir dbsnp
    cd dbsnp
    wget ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/hg19/dbsnp_138.hg19.vcf.gz
    wget ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/hg19/dbsnp_138.hg19.vcf.idx.gz
    gunzip dbsnp_138.hg19*.gz
    cd ../../

While you are downloading the dbsnp database, the STAR index can be created, for this untar the _bin.tar.gz_ file to get the STAR binary and use this to index the (unzipped) FASTA file you just downloaded. Here 8 threads are used:

    tar -xvf bin.tar.gz
    mkdir ref/STAR_ref/
    ./bin/STAR --genomeDir ref/STAR_ref/ --genomeFastaFiles ref/ucsc.hg19.fasta --runMode genomeGenerate --runThreadN 8

This will create a folder containing the STAR genome which will be uploaded to HDFS to be used in Halvade in the last step. Note that this process needs at least 32 GBytes of RAM memory to complete successfully.

### GATK
Halvade uses GATK to run, so the binary needs to be present in the bin.tar.gz file. We have already extracted this bin.tar.gz file which resulted in a bin/ directory. Add the _GenomeAnalysisTK.jar_ file to this folder and with this bin folder make a new bin.tar.gz file:

    cp GenomeAnalysisTK.jar bin/
    rm bin.tar.gz
    tar -cvzf bin.tar.gz bin/*


## Step 2: Installing and Configuring Hadoop
To run Hadoop on a single node, it is advised to install Hadoop in psuedo-distributed mode. The following instructions are based on [this](https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/SingleCluster.html) tutorial and can be used for additional information. Hadoop requires ssh and rsync to run, to install these on your system, run these commands (on Ubuntu):

    sudo apt-get install ssh rsync

We will install Hadoop in _/home/<username>/hadoop_ for easy access. Download and unzip the Hadoop distribution (here 2.7.2):

    mkdir /home/<username>/hadoop
    cd /home/<username>/hadoop
    wget http://www.eu.apache.org/dist/hadoop/common/hadoop-2.7.2/hadoop-2.7.2.tar.gz
    tar -xvf hadoop-2.7.2.tar.gz
    cd hadoop-2.7.2

To configure the Hadoop installation to run in psuedo-distributed mode edit these files as follows, creating the file or replacing the line if necessary. We assume the one node in the cluster has 128 GBytes of RAM and 24 CPU cores with simultaneous multi threading enabled.

**etc/hadoop/hadoop-env.sh**:

	export JAVA_HOME=/your/java/bin/directory

If a line like the following is present in the _hadoop-env.sh_ file, then this should be commented out by adding a **#** in front of the line. This will increase the performance of the Halvade Uploader tool.

	export HADOOP_CLIENT_OPTS="-Xmx512m $HADOOP_CLIENT_OPTS"

**etc/hadoop/core-site.xml**:

	<configuration>
	    <property>
	        <name>fs.defaultFS</name>
	        <value>hdfs://localhost:9000</value>
	    </property>
	</configuration>

**etc/hadoop/hdfs-site.xml**:

	<configuration>
		<property>
		    <name>dfs.replication</name>
		    <value>1</value>
		</property>
	</configuration>

**etc/hadoop/mapred-site.xml**:

    <configuration>
        <property>
            <name>mapreduce.framework.name</name>
            <value>yarn</value>
        </property>
        <property>
            <name>mapreduce.task.timeout</name>
            <value>1800000</value>
        </property>
    </configuration>

**etc/hadoop/yarn-site.xml**:

    <configuration>
        <property>
            <name>yarn.nodemanager.aux-services</name>
            <value>mapreduce_shuffle</value>
        </property>
        <property>
            <name>yarn.nodemanager.resource.memory-mb</name>
            <value>131072</value>
        </property>
        <property>
            <name>yarn.nodemanager.resource.cpu-vcores</name>
            <value>48</value>
        </property>
        <property>
            <name>yarn.scheduler.maximum-allocation-mb</name>
            <value>131072</value>
        </property>
        <property>
            <name>yarn.scheduler.minimum-allocation-mb</name>
            <value>512</value>
        </property>
        <property>
            <name>yarn.scheduler.maximum-allocation-vcores</name>
            <value>48</value>
        </property>
        <property>
            <name>yarn.scheduler.minimum-allocation-vcores</name>
            <value>1</value>
        </property>
        <property>
            <name>yarn.nodemanager.vmem-check-enabled</name>
            <value>false</value>
        </property>
        <property>
            <name>yarn.nodemanager.pmem-check-enabled</name>
            <value>false</value>
        </property>
    </configuration>


For **etc/hadoop/capacity-scheduler.xml** just change the following value and leave all the others the same. This allows Yarn to schedule containers based on available CPU cores and memory instead of only taking into account the memory:

    <property>
        <name>yarn.scheduler.capacity.resource-calculator</name>
        <value>org.apache.hadoop.yarn.util.resource.DominantResourceCalculator</value>
    </property>


Additionally we need to make sure that that the node can make a passwordless connection to localhost with ssh, check if `ssh localhost` works without a password. If this isn't the case run the following commands:

    ssh-keygen -t dsa -P '' -f ~/.ssh/id_dsa
    cat ~/.ssh/id_dsa.pub >> ~/.ssh/authorized_keys
    chmod 0600 ~/.ssh/authorized_keys

Now we need to format the NameNode (which creates a HDFS directory in _/tmp_) and start the HDFS and Yarn services, do this as follows:

    bin/hdfs namenode -format
    sbin/start-dfs.sh
    sbin/start-yarn.sh
    bin/hdfs dfs -mkdir -p /user/<username>

Now Hadoop can be run from the `bin/hadoop` command but we need to add this to the `PATH` so the Halvade script will be able to run. To do this either run the following command to use the current terminal or add this line to your `.bashrc` file and then open a new terminal so the changes are loaded:

    export PATH=$PATH:/home/<username>/hadoop/hadoop-2.7.2/bin

## Step 3: Running Halvade
### Prepare the data
Because we use only one node in this example, the reference can be stored on local scratch so that Halvade doesn't have to make a local copy itself. We will use the directory where we already downloaded the reference files to, in this example we will use _/home/<username>/halvade_ as this directory. In order for Halvade to find all the reference files we need to make some empty files that will provide information to Halvade about the names of all files. For the GATK reference you need to create this files, based on the FASTA filename, e.g. _ucsc.hg19.fasta_. Next, the STAR genome folder and dbSNP folder should be marked, all can be done by creating these three files:

    cd /home/<username>/halvade/ref/
    touch ucsc.hg19.gatk_ref
    touch STAR_ref/.star_ref
    touch dbsnp/.dbsnp

The folder should now contain these files:

    > find ./
    ./dbsnp/.dbsnp
    ./dbsnp/dbsnp_138.hg19.vcf.idx
    ./dbsnp/dbsnp_138.hg19.vcf
    ./STAR_ref
    ./STAR_ref/chrName.txt
    ./STAR_ref/SAindex
    ./STAR_ref/Genome
    ./STAR_ref/.star_ref
    ./STAR_ref/chrLength.txt
    ./STAR_ref/genomeParameters.txt
    ./STAR_ref/chrStart.txt
    ./STAR_ref/SA
    ./STAR_ref/chrNameLength.txt
    ./ucsc.hg19.dict
    ./ucsc.hg19.gatk_ref
    ./ucsc.hg19.fasta
    ./ucsc.hg19.fasta.fai


The input data needs to be preprocessed and stored onto HDFS, this is done with HalvadeUploaderWithLibs.jar. The _bin.tar.gz_ still needs to be available on HDFS as it will be accessed in the distributed cache. For better performance it is advised to increase the Java heap memory for the hadoop command and revert it back after, run these commands:

    cd ../
    hdfs dfs -mkdir -p /user/<username>/halvade/
    hdfs dfs -put bin.tar.gz /user/<username>/halvade/
    export HADOOP_HEAPSIZE=32768
    hadoop jar HalvadeUploaderWithLibs.jar -1 ENCFF005NLJ.fastq.gz -2 ENCFF635CQM.fastq.gz -O /user/<username>/halvade/in/ -t 8
    export HADOOP_HEAPSIZE=""

### Configure Halvade
Now some configurations need to be set to run Halvade properly, in _example.config_ the basic options are provided, copy this file and adjust accordingly, assuming the single node cluster has 128 GBytes of memory and 24 cores with simultaneous multi threading:

    N=1
    M=128
    C=24
    B="/user/<username>/halvade/bin.tar.gz"
    D="file:///home/<username>/halvade/ref/dbsnp/dbsnp_138.hg19.vcf"
    R="file:///home/<username>/halvade/ref/ucsc.hg19"
    S="file:///home/<username>/halvade/ref/STAR_ref/"
    refdir="/home/<username>/halvade/ref/"
    I="/user/<username>/halvade/in/"
    O="/user/<username>/halvade/out/"
    smt
    rna
    P

Where _/home/<username>/halvade/ref/_ contains the STAR reference, the FASTA reference and the dbSNP file. This is expected to be a local directory so this doesn't require a prefix. We advise to use Picard during the preprocessing step on a cluster where each core has less than 16 GBytes of RAM to increase performance.

### Run Halvade
Now everything has been set and running Halvade can be done with this command:

    python runHalvade.py example.config

When Halvade is finished, a VCF file will be created called _/user/\<username\>/halvade/out/merge/HalvadeCombined.vcf_ which contains all called variants.