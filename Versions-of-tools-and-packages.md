### Do I need to use specific versions of the packages/tools/dependencies? 

As stated in the README, WISECONDOR was developed and tested using Python2.7. Below you will find the versions of the other tools used:

Numpy    1:1.6.2-1ubuntu1 (quantal)
Matplotlib    1.1.1-1 (quantal)
Biopython    1.60-0ubuntu1 (quantal)
Samtools    0.1.18
BWA    0.6.2
SOAP2    2.21

We have seen deviating results when using different versions of Numpy (also tested 1:1.6.1-6ubuntu1 precise). The older version seemed to result in slightly smaller calls. This is probably caused by the difference in handling the empty bins in the script. We recommend the use of the newer version.
We have not yet tested WISECONDOR using other versions of the other tools. We are always interested in your experiences and observations using different versions.