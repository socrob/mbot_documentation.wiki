# Training
See the documentation in the data augmentation package [here](http://dante.isr.tecnico.ulisboa.pt/socrob_at_home/isr_monarch_robot/blob/kinetic/mbot_tools/data_augmentation/README.md)

# Usage
To run the object perception packages launch the following 

```bash
roslaunch mbot_perception_launch mbot_perception.launch
```

check the detections on the topics `/mbot_perception/generic_detector/detection_image/compressed`, `/mbot_perception/specific_detector/detection_image/compressed`, using `rqt_image_view` or rviz.

Note: other packages like `mbot_semantic_mapping`, or `people_following` use these detections and compute higher level perception information.