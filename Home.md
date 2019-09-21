# Welcome to the pdsw19-reprod wiki!

## Intro
All experimental results included in the evaluation are scripted for reproducibility. Running the experiments requires obtaining a Cloudlab account and obtaining access to a Cloudlab-supported project. See instructions for requesting an account on the Cloudlab website: [https://cloudlab.us](https://cloudlab.us/)

Note reproducing experiments will require adding an SSH key from your machine to your list of Managed Keys in the Cloudlab.

Reproducing experiments from the evaluation breaks down into three major steps:
- Spin up a Cloudlab cluster instance using one of the project profiles
- Run the setup script associated with the kind of experiments you wish to run
- Choose and run the experiment script you want to run

## Spinning Up a Cloudlab Instance
| shared profile name | description | profile link |
| --- | --- | --- |
crossdb-1osds-c220g5-ub18 | 1 OSD cluster | https://www.cloudlab.us/p/a43a8f27-8331-11e9-8677-e4434b2381fc |
crossdb-2osds-c220g5-ub18 | 2 OSD cluster | https://www.cloudlab.us/p/01c1aa4a-bc9a-11e9-8677-e4434b2381fc |
crossdb-4osds-c220g5-ub18 | 3 OSD cluster | https://www.cloudlab.us/p/c3be272e-bc9a-11e9-8677-e4434b2381fc |
crossdb-8osds-c220g5-ub18 | 4 OSD cluster | https://www.cloudlab.us/p/2ff54b83-bc9b-11e9-8677-e4434b2381fc |  

1. Go to the "Experiments" tab and start a new experiment.
2. Change the profile to one of the profiles listed in Table \ref{tab:sharedprofiles} and hit Next.
3. Input a name, choose your project name, select the "Cloudlab Wisconsin" cluster, and press Next.
4. Optionally change the default experiment duration, then press Next.
5. Depending upon the size of the cluster, this could take a while. A 1 OSD profile will take a few minutes. The result is a minimal Ubuntu18 machine with no software from the paper yet.
6. All experiments are run with Ubuntu 18.04 on c220g5 hardware containing the following specifications:
* 2 x Intel Xeon Silver 4114 10-core 2.20 GHz CPUs
* 192GB ECC DDR4-2666 RAM
* 1 x 1TB 7200 RPM 6G SAS HDD
* 1 x Intel DC S3500 480 GB 6G SATA SSD
* Dual-port Intel X520-DA2 10Gb NIC (PCIe v3.0, 8 lanes)
* Onboard Intel i350 1Gb

# [ QUERY EXPERIMENTS ]
# Running Setup and Install
1. On your local machine, create a generic SSH key (e.g. generickey.id\_rsa). This key will be used to network the nodes in the test cluster.
2. Obtain the SSH information for the \textbf{client0} node of your cluster by clicking on the List tab in the Cloudlab UI.
3. Run the following command to copy (i) a private SSH key over to \textbf{client0} and (ii) clone the setup repository on the client node. 
```
# on your machine :
export IPADDR=<the address of client0> ;
scp -i ~/.ssh/generickey.id\_rsa ~/.ssh/generickey.id\_rsa yourCloudlabUsername@$IPADDR:~/ ;
ssh -i ~/.ssh/generickey.id\_rsa yourCloudlabUsername@$IPADDR "git clone https://github.com/KDahlgren/pdsw19-reprod" ;
```
4. Then SSH into the \textbf{client0} machine and execute the installation script:
```
# on your machine :
ssh -i ~/.ssh/generickey.id\_rsa yourCloudlabUsername@IPADDR;
# on the client0 machine :
bash pdsw19-reprod/scripts/skyhookdm-ceph-install-wrapper.sh <nosds> <generickey-path>
```
5. Prepare the data for use in the experiments. Create objects in Arrow and Flatbuffer-Flexbuff (FBX) format.
```
./create_objs.sh ;
```
6. Prepare the data for use in the experiments:
```
bash pdsw19-reprod/scripts/create_objs.sh ;
```
7. Load the data for experiments. This creates all 4 data pools, lineitem and ncols100 for FBX and Arrow, and loads the sample objects.
```
./load-wrapper-10MB.sh <nosds> <nobjects> ;
# e.g.
# ./load_data-10MB.sh 2 10000 ;
```
8. Run experiments from the Skyhook build directory.
```
cd /mnt/sda4/skyhookdm-ceph/build ;
./run_query_test_lineitem.sh  -n <numobjs> -p <poolname> -r <numruns-to-average> -o <numosds>  -s <schemaname, i.e. "lineitem" or ncols100"> ;
```
9. LINEITEM DATASET QUERIES
```
./run_query_test_lineitem.sh  -n 10000 -p lineitem.10MB.fbx   -r 3 -o 8  -s "lineitem" | tee  runquery.8osds.lineitem.10MB.fbxclient0.log
./run_query_test_lineitem.sh  -n 10000 -p lineitem.10MB.arrow -r 3 -o 8  -s "lineitem" | tee  runquery.8osds.lineitem.10MB.arrow.client0.log
```
10. NCOLS100 DATASET QUERIES
```
./run_query_test_ncols100.sh  -n 10000 -p lineitem.10MB.fbx   -r 3 -o 8  -s "ncols100" | tee  runquery.8osds.ncols100.10MB.fbxclient0.log
./run_query_test_ncols100.sh  -n 10000 -p lineitem.10MB.arrow -r 3 -o 8  -s "ncols100" | tee  runquery.8osds.ncols100.10MB.arrow.client0.log
```

# [ TRANSFORM EXPERIMENTS ] 
## Running Setup and Install
1. Spin up a cluster using the instructions above.
2. Obtain the IP address of the client0 node.
3. On your machine, set the following variables:
```
# on your machine :
export IPADDR="<ip or domain address of client0>" ;
export CLOUDLAB_USER="<your cloudlab username>" ;
export CLOUDLAB_KEY_PATH=~/.ssh/ ;
export CLOUDLAB_KEY="<name of your cloudlab key file>" ;
scp -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR:~/ ;
ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR "git clone https://github.com/KDahlgren/pdsw19-reprod" ;
# e.g.
# export IPADDR="c220g5-110501.wisc.cloudlab.us" ;
# export CLOUDLAB_USER="kat" ;
# export CLOUDLAB_KEY_PATH=~/.ssh/ ;
# export CLOUDLAB_KEY="cloudlab.id_rsa" ;
# scp -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR:~/ ;
# ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR "git clone https://github.com/KDahlgren/pdsw19-reprod" ;
```

2. IF RUNNING A 4 OSD CLUSTER:
```
# on your machine
# 4 OSDS!!!
ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR ;
export NUM_OSDS=4 ;
export CLOUDLAB_KEY=“~/.ssh/<name of your cloudlab key file>" ;
time bash pdsw19-reprod/scripts/transforms-skyhookdm-ceph-install-wrapper.sh $NUM_OSDS $CLOUDLAB_KEY ;
# e.g.
# ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR ;
# export NUM_OSDS=4 ;
# export CLOUDLAB_KEY=“~/.ssh/cloudlab.id_rsa" ;
# time bash pdsw19-reprod/scripts/transforms-skyhookdm-ceph-install-wrapper.sh $NUM_OSDS $CLOUDLAB_KEY ;
```

3. IF RUNNING AN 8 OSD CLUSTER:
```
# on your machine
# 8 OSDS!!!
ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR ;
export NUM_OSDS=8 ;
export CLOUDLAB_KEY=“~/.ssh/<name of your cloudlab key file>" ;
time bash pdsw19-reprod/scripts/transforms-skyhookdm-ceph-install-wrapper.sh $NUM_OSDS $CLOUDLAB_KEY ;
# e.g.
# ssh -i $CLOUDLAB_KEY_PATH/$CLOUDLAB_KEY $CLOUDLAB_USER@$IPADDR ;
# export NUM_OSDS=8 ;
# export CLOUDLAB_KEY=“~/.ssh/cloudlab.id_rsa" ;
# time bash pdsw19-reprod/scripts/transforms-skyhookdm-ceph-install-wrapper.sh $NUM_OSDS $CLOUDLAB_KEY ;
```

4. Run the experiments from the Skyhook build directory.
```
# on client0
cd /mnt/sda4/skyhookdm-ceph/build/ ;
```

5. IF RUNNING THE TRANSFORM EXPERIMENTS ON A 4 OSD CLUSTER: 
```
# 4 osds
bash run_transform_tests.sh 4 100 paper_exps True 10 1 1000 1000srcs_1target_10MB ncols100 10 ;
```

6. IF RUNNING THE TRANSFORM EXPERIMENTS ON AN 8 OSD CLUSTER: 
```
# 8 osds
bash run_transform_tests.sh 8 100 paper_exps True 10 1 1000 1000srcs_1target_10MB ncols100 10 ;
```