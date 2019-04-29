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
docker pull 140.96.29.39:5000/mlmonkey:0.1
```
Create a directory that will serve as a workspace for benchmarks. Repository and datasets and logs will be saved 
here. This directory will be mounted inside containers.
```
cd /home/user
mkdir workspace
export WORKDIR=/home/user/workspace
```
Start docker with mounted direcrory `workspace` .
```
docker run -it --runtime nvidia -e WORKDIR=$WORKDIR -v /var/run/docker.sock:/var/run/docker.sock -v $WORKDIR:/workspace 140.96.29.39:5000/mlmonkey:0.1
```
### Run script
Inside docker container:
```
bash /run.sh
```
This script will checkout repository and download COCO dataset. If it wasn't done yet. Script checks is the specific folder exists and decides whether to download or not. If folder exists, but content was modified or removed, script will NOT download!

Logs are saved into `/workspace/logs`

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

bash /run.sh
```
