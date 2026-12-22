# Autonomous Dining Service Robot

A small-scale robot that scans for plates, distinguishes empty plates from those holding food, and delivers a plate to a designated table in a simulated restaurant.

[Watch the final demo](https://youtu.be/sNF4TxTJK3E) · [Watch the first prototype](https://youtu.be/ru0SwnUDgf8)

![Overview of the dining service robot](figures/Project%20Overview.png)

I built this prototype to explore how automating plate pickup and delivery could reduce labor costs and improve service efficiency in restaurants. I designed the mechanical hardware, collected and annotated the image dataset, trained the YOLOv8n detector, and implemented the control software for pickup and delivery.

## How the robot picks up a plate

The key design decision was to **move the chassis to align the gripper with the plate**. In my first prototype, extending a two-degree-of-freedom arm shifted the robot’s center of mass. The chassis became less stable just as the gripper needed to line up with the plate.

I removed the extending arm and mounted the gripper directly on the front of the chassis. This reduced the load, but it also meant the gripper could no longer reach forward independently. The wheels now handle the final approach.

![Mechanical design of the plate gripper](figures/gripper_design.png)

### Detecting plates from the robot’s viewpoint

A YOLOv8 model trained on an existing plate dataset struggled with the fixed viewing angle of the onboard camera. I collected and annotated **295 images** from the robot’s perspective, then trained [YOLOv8n](Training/YOLOv8_Training.py) on this dataset to recognize two classes — **empty plates** and **plates with food**.

The detector provides both the plate’s class and its location in the image. The controller uses that location to guide the approach.

### Aligning the gripper with visual feedback

1. The controller compares the plate’s position in the camera image with the target position for pickup.
2. A proportional (P) controller converts the position error into Mecanum wheel commands. Larger errors produce larger corrections.
3. As the chassis moves, the camera provides an updated plate position. The controller reduces the correction as the plate approaches the target.
4. Once aligned, the gripper picks up the plate.

In early trials, the robot rarely picked up a plate successfully. After I tuned the proportional controller, I observed very few missed pickups. I did not log individual attempts or measure positioning error, so these observations are qualitative.

![Visual feedback and proportional control during the final approach](figures/P_Control.png)

## Delivering the plate

An ArUco marker identifies the destination table in the test setup. The robot uses proportional control to adjust its approach as it tracks the marker. When the marker reaches the red reference line in the camera image, the robot stops and sets down the plate.

![ArUco marker and red stopping line in the camera view](figures/ArUco_Marker_Detection.png)

## Detection results

I trained YOLOv8n for 300 epochs. The [training configuration](Training/YOLOv8_Training%20Data/args.yaml) identifies the starting weights as `yolov8n.pt`. The [training log](Training/YOLOv8_Training%20Data/results.csv) reports these bounding-box metrics on the validation set at epoch 300.

| Precision | Recall | mAP@0.50 | mAP@0.50–0.95 |
| ---: | ---: | ---: | ---: |
| 99.72% | 100.00% | 99.50% | 96.25% |

These scores measure how well the model detected and classified plates in the validation images. They do not measure physical pickup or delivery success.

![YOLOv8 training curves, normalized confusion matrix, and detections](figures/YOLOv8_train%26test_result.png)

## System architecture

On the Raspberry Pi 4, I observed a delay of **about five seconds** in vision processing alone, before sending any commands to the wheels or gripper. By the time the controller received the plate position, the robot could already have moved. I migrated inference and high-level control to an NVIDIA Jetson Orin Nano to reduce this delay.

![System architecture and hardware connections](figures/System%20Overview.png)

| Component | Role |
| --- | --- |
| USB or CSI camera | Captures images for plate detection and marker tracking |
| NVIDIA Jetson Orin Nano | Runs YOLOv8 inference and computes motion commands |
| Arduino Mega 2560 | Executes low-level motor commands received over UART |
| L298N motor drivers and DC motors | Drive the chassis and pickup mechanism |
| Mecanum wheels | Position the chassis during pickup and delivery |
| Front-mounted gripper | Picks up and releases plates |

The software uses Python 3.9+, C++, OpenCV, and Ultralytics YOLOv8. Hardware communication uses UART and I²C. I designed the mechanical parts in SolidWorks and used 3D printing to fabricate the prototype.

## Repository guide

- [Perception](Perception/) — Computer vision code
- [Training](Training/) — Model training materials
- [Source code](src/) — Robot software
- [Figures](figures/) — Mechanical designs, system diagrams, and detection results

## Research background

I developed this robot as an undergraduate research project in the Department of Electrical Engineering at National Taiwan Ocean University, with funding from Taiwan’s National Science and Technology Council (NSTC).

**Researcher** — Hsin-Wei Lin  
**Advisor** — Prof. Chih-Yung Cheng
