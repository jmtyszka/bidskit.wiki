# BIDSKIT

## Installation

There are two options available for installation and running the BIDS conversion:

### Docker Image 
(This assumes you have Docker installed on your system (https://docs.docker.com/engine/installation/)

Simply pull the docker image of this app from Docker Hub and point to your DICOM folders as below:

<pre> docker pull rnair07/bidskit </pre> (This downloads the bidskit docker image to your system)

You could also skip the above step and directly run the command below instead and it will automatically pull the image for you + run the conversion.

<pre> docker run -it -v /PATH_TO_YOUR_RAW_DICOM_FOLDER/:/mnt rnair07/bidskit --indir=/mnt/DICOM --outdir=/mnt/BIDS </pre>

where PATH_TO_YOUR_RAW_DICOM is the *root directory* containing the *mydicom* folder as shown in the file structure below. 

### From Source
Clone the repository, add the resulting directory to your path and install dependencies mentioned below (_Will upgrade this to a python setup soon_).

<pre>
% git clone https://github.com/jmtyszka/bidskit.git
</pre>

**Dependencies**
This release was developed under Python 3.7 (os, sys, argparse, subprocess, shutil, json, glob). Other dependencies include:
1. pydicom 1.2.2 (current PyPi version)
2. Chris Rorden's dcm2niix - the current version at the time of writing is v1.0.20181125 ([source](https://github.com/rordenlab/dcm2niix) or [precompiled binaries](https://www.nitrc.org/frs/?group_id=889))

