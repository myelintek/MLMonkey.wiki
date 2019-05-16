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
docker pull 140.96.29.39:5000/mlmonkey:0.4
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
docker run -it --runtime nvidia -e WORKDIR=$WORKDIR -v /var/run/docker.sock:/var/run/docker.sock -v $WORKDIR:/workspace -v /path/to/tfrecords:/tfrecords -p 80:80 140.96.29.39:5000/mlmonkey:0.4
```
### Run script
Inside docker container:
```
service lighttpd start
bash /scripts/run.sh
```
Script runs three tests: gpu scalability test, real vs fake data input, object detection on COCO. 
This script will checkout mlperf repository and download COCO dataset by itself, if it wasn't done yet.

Logs are saved into `/workspace/logs`

Open machine ip address in web browser to check visualization of results.   
### Troubleshooting
If `FileNotFoundError` occurs, probably there was a problem while downloading dataset.
Check dataset folder 
```
ls /workspace/mlperf/training/object_detection/pytorch/datasets/coco/
annotations/   train2014/    val2014/
```
If the directories aren't there or are empty download and unzip next archives manually, then run script again.
```
cd /workspace/mlperf/training/object_detection/pytorch/datasets/coco/
curl -O https://dl.fbaipublicfiles.com/detectron/coco/coco_annotations_minival.tgz
tar xzf coco_annotations_minival.tgz

curl -O http://images.cocodataset.org/zips/train2014.zip
unzip train2014.zip

curl -O http://images.cocodataset.org/zips/val2014.zip
unzip val2014.zip

curl -O http://images.cocodataset.org/annotations/annotations_trainval2014.zip
unzip annotations_trainval2014.zip

bash /scripts/run.sh
```
