### Overview
This page is going to describe how to run benchmarks. 
Benchmarks used in this test suit are:
https://github.com/mlperf/training

https://github.com/tensorflow/benchmarks

### Prerequisites
[Docker](https://docs.docker.com/install/linux/docker-ce/debian/) 

[Nvidia-docker2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)).

### Start docker container
Pull docker image
```
docker pull 140.96.29.39:5000/myelintek/mlmonkey:latest
```
Create a directory that will serve as a workspace for benchmarks. Repository and datasets and logs will be saved 
here. This directory will be mounted inside containers.
```
cd /home/$USER
mkdir workspace
export WORKDIR=/home/$USER/workspace
```
Start docker with mounted direcrory `workspace` .
Mount ImageNet dataset converted to tfrecords into /tfrecords folder. [Instruction](https://github.com/tensorflow/models/tree/master/research/inception#getting-started) how to get ImageNet. If benchmarking script cannot find /tfrecords folder it will skip real data ImageNet training.

Forward port 80 to container to check results.
```
docker run -it --runtime nvidia -e WORKDIR=$WORKDIR -v /var/run/docker.sock:/var/run/docker.sock -v $WORKDIR:/workspace -v /path/to/tfrecords:/tfrecords -p 80:80 140.96.29.39:5000/myelintek/mlmonkey:latest
```
### Run script
Inside docker container:
```
service lighttpd start
bash /scripts/run.sh
```
Script runs next tests: gpu scalability test, real vs fake data input, full Imagenet training, rnn translator. 
This script will checkout mlperf repository and download COCO dataset by itself, if it wasn't done yet.

Logs are saved into `/workspace/logs`

Open machine ip address in web browser to check visualization of results.   