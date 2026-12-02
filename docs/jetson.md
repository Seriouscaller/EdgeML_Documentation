# Jetson Nano Orin

Links and Resources:  
https://forums.developer.nvidia.com/t/links-to-jetson-nano-resources-wiki/71639
https://github.com/dusty-nv/jetson-inference#system-setup

Getting started with AI on the Jetson:
https://github.com/dusty-nv/jetson-inference
https://www.youtube.com/watch?v=QXIwdsyK7Rw&list=PL5B692fm6--uQRRDTPsJDp4o0xbzkoyf8&index=10


Remote Connect to the Jetson
https://developer.nvidia.com/embedded/learn/tutorials/vnc-setup

Deploying a model on the Jetson:
https://docs.nvidia.com/deeplearning/tensorrt/latest/getting-started/quick-start-guide.html#quick-start-guide


### Running YOLO computervision model on the Jetson Nano Orin

#### Tutorial Documents for Ultralytics YOLO26 model
https://docs.ultralytics.com/models/yolo26?utm_source=infl&utm_medium=general&utm_campaign=yolo26&utm_term=edjeelectronics

https://docs.ultralytics.com/guides/nvidia-jetson

Finding a dataset:
https://platform.ultralytics.com/explore?q=human
https://platform.ultralytics.com/katto/datasets/human-dataset


Premade Colab:
https://colab.research.google.com/github/EdjeElectronics/Train-and-Deploy-YOLO-Models/blob/main/Train_YOLO_Models.ipynb#scrollTo=cfaWho47RGDf

## Quickstart for Yolo on the Jetson
```
git clone https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models.git yolo
```

Navigate into the folder 'yolo'
To install necessary packages:
```
bash utils/jetson_install_yolo.sh
```
After install, reboot.

#### Different versions of YOLO model
![alt text](../images/yolo_versions.png)

To download the model:
Terminal:
Navigate to the yolo folder
To download the s (small) version type:
yolo export model=yolo26s.pt format=engine half=True

Takes 10 minutes
Converts the model to TensorRT format for the Jetson

Once finished, in the yolo folder, there will be a yolo26s.engine file which is our model

https://github.com/EdjeElectronics/Train-and-Deploy-YOLO-Models
To try the model on the Jetson with the camera:
Navigate to the yolo folder
python yolo_detect.py --model=yolo26s.engine --source=usb0 --resolution=1280x720
