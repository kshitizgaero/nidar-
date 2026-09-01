# 🚁 Disaster Management using Autonomous Multi-UAV System

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue)](https://github.com/kshitizgaero)
[![ROS](https://img.shields.io/badge/ROS-Melodic-orange)](https://www.ros.org/)
[![YOLO](https://img.shields.io/badge/YOLO-Object%20Detection-red)](https://pjreddie.com/darknet/yolo/)

**National NIDAR Competition 2026** | **IIT Kanpur** | **Gautam Buddha University, Greater Noida**

---

## 📌 Project Overview

A coordinated multi-UAV system for disaster management, combining **autonomous aerial search**, **AI-based victim detection**, **victim localization**, **mission coordination**, **path planning**, and **medical-kit delivery**.

| Aspect | Details |
| :--- | :--- |
| **Project Type** | Multi-UAV Disaster Management System |
| **Duration** | Aug 2025 – Jan 2026 |
| **Team** | Group Project (Team Aero-Nexis) |
| **Representation** | IIT Kanpur |
| **Venue** | Gautam Buddha University, Greater Noida |
| **Supervisor** | Prof. Navrose, Helicopter and VTOL Lab, Dept. of Aerospace Engineering, IIT Kanpur |
| **Status** | ✅ Completed – Validated through real-time outdoor testing |

---

## 🎯 Problem Statement

Disaster-response missions require large areas to be searched rapidly while ground access is limited or unsafe. Aerial reconnaissance can accelerate victim identification, but detecting a victim is only the first stage. The detected target must also be **localized geographically**, **communicated** to the delivery system, and **converted** into an efficient delivery mission.

### Mission Flow


### Mission Objective

| Objective | Description |
| :--- | :--- |
| **Search** | Autonomously search a designated disaster-affected area |
| **Detect** | Detect human/victim targets using aerial imagery |
| **Localize** | Localize detected victims geographically |
| **Coordinate** | Relay target coordinates through a central ground station |
| **Plan** | Plan an efficient route across multiple flagged targets |
| **Navigate** | Navigate the delivery UAV autonomously |
| **Deliver** | Deliver medical kits with minimal human intervention |

---

## 🏗️ System Architecture

### Overall System Flow

### Four-Stage Architecture

| Stage | Function |
| :--- | :--- |
| **Scout UAV** | Aerial reconnaissance and victim detection |
| **Localization** | Conversion of detected targets into geographic coordinates |
| **Ground Station** | Target coordination and information relay |
| **Delivery UAV** | Path planning, autonomous navigation, and medical-kit delivery |

---

## 🛰️ Scout UAV

The scout UAV performed the reconnaissance and perception stage of the mission.

### Primary Functions

- Autonomous area scanning
- Aerial image acquisition
- Human/victim detection
- Victim localization
- Generation of target coordinates
- Relay of target information to the ground station

**Performance:** The scout UAV autonomously scans approximately **10 hectares in 20 minutes**.

---

## 👁️ Computer Vision System

### Perception Pipeline


### Key Features

- **Camera:** Monocular RGB camera
- **Model:** YOLO-based object detection
- **Dataset:** Custom-annotated aerial-view image dataset
- **Optimization:** Real-time onboard deployment
- **Purpose:** Aerial victim detection

---

## 📊 Dataset Preparation

A custom-annotated aerial-view image dataset was prepared for the victim-detection system.

### Dataset Development Workflow

| Step | Description |
| :--- | :--- |
| 1 | Preparation of aerial-view imagery |
| 2 | Identification of human/victim targets |
| 3 | Image annotation |
| 4 | Dataset preparation for model training |
| 5 | Model training and fine-tuning |
| 6 | Preparation for real-time inference |

---

## 🧠 YOLO Model Development

The YOLO object-detection model was trained and fine-tuned using the custom-annotated aerial-view dataset.

### Model Pipeline


---

## 📍 Victim Geotagging

A **triangulation-based geotagging algorithm** was implemented to localize detected victims using a **ground-plane assumption**.

### Localization Flow

---

## 📡 Ground Station

The central ground station acted as the coordination layer between the scout UAV and delivery UAV.

### Functions

- Receives target information from scout UAV
- Relays target coordinates for delivery-mission planning
- Maintains coordination between UAVs

---

## 📦 Delivery UAV

The delivery UAV was responsible for responding to the targets identified by the scout UAV.

### Primary Functions

- Receive target coordinates
- Process multiple flagged targets
- Determine an efficient target sequence
- Plan the delivery trajectory
- Navigate autonomously
- Deliver medical kits

**Human intervention:** Limited to the **final payload-release stage**.

---

## 🧭 Multi-Target Path Planning

A **shortest-path optimization algorithm** was designed for the delivery UAV.

### Planning Workflow


---

## 🤖 Multi-UAV Coordination

The project implemented a **coordinated scout-and-delivery dual-quadcopter system on ROS**.

| UAV | Role |
| :--- | :--- |
| **Scout UAV** | Reconnaissance, Camera-based perception, Victim detection, Victim localization, Target-coordinate generation |
| **Ground Station** | Target information handling, Mission coordination, Coordinate relay |
| **Delivery UAV** | Target reception, Path optimization, Autonomous navigation, Medical-kit delivery |

---

## 🔄 Complete Perception-to-Action Pipeline


---

## 🌿 UAV Airframe Fabrication

### Cane-Grass Bio-Composite

The airframes were fabricated using a lightweight **cane-grass bio-composite** developed at IIT Kanpur.

| Property | Approximate Value |
| :--- | :--- |
| **Tensile Strength** | ~320 MPa |
| **Density** | ~500 kg/m³ |

**Advantages:**
- Sustainable alternative to carbon fiber
- Low-cost rapid prototyping
- Lightweight structural option

---

## 🧪 System Integration

The project required integration across multiple engineering domains:

| Domain | Subsystems |
| :--- | :--- |
| **UAV Structures** | Airframe fabrication, composite materials |
| **UAV Systems** | Flight controllers, propulsion, navigation |
| **Computer Vision** | YOLO, object detection, image processing |
| **Artificial Intelligence** | Model training, inference, real-time deployment |
| **Geometric Localization** | Triangulation, geotagging, coordinate transformation |
| **Robotics Middleware** | ROS, multi-UAV coordination |
| **Path Planning** | Shortest-path optimization, route planning |
| **Autonomous Navigation** | Waypoint navigation, UAV control |
| **Payload Delivery** | Medical-kit release mechanism |

---

## 🌍 Outdoor Testing and Validation

The complete system was validated through **real-time outdoor testing**.

### Testing Workflow

| Step | Activity |
| :--- | :--- |
| 1 | Aerial search |
| 2 | Victim detection |
| 3 | Victim localization |
| 4 | Coordinate relay |
| 5 | Target assignment |
| 6 | Path planning |
| 7 | Delivery-UAV navigation |
| 8 | Medical-kit delivery |

**Result:** Reliable computer-vision-based victim detection and coordinated autonomous delivery with minimal human intervention.

---

## 🔧 Key Engineering Challenges

| Challenge | Approach |
| :--- | :--- |
| **Aerial Victim Detection** | Developed and fine-tuned YOLO model using custom aerial-view dataset |
| **Geographic Localization** | Triangulation-based geotagging using ground-plane assumption |
| **Multi-UAV Coordination** | ROS-based dual-quadcopter architecture with central ground station |
| **Multi-Target Delivery** | Shortest-path optimization algorithm for delivery-route planning |
| **Real-World Deployment** | Validated complete pipeline through real-time outdoor testing |

---

## 🏆 Key Results

- ✅ Developed a coordinated dual-quadcopter disaster-response system
- ✅ Scout UAV autonomously scans **10 hectares in 20 minutes**
- ✅ YOLO-based victim detection with custom-annotated dataset
- ✅ Trained and fine-tuned model for aerial search application
- ✅ Optimized inference pipeline for real-time onboard deployment
- ✅ Triangulation-based victim geotagging under ground-plane assumption
- ✅ Target coordinates relayed through central ground station
- ✅ Shortest-path optimization for multiple flagged targets
- ✅ Autonomous delivery-UAV navigation
- ✅ Human intervention limited to final payload-release stage
- ✅ Airframes fabricated using lightweight cane-grass bio-composite
- ✅ Complete AI-enabled perception-to-action pipeline validated through outdoor testing

---

## 🛠️ Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Robotics & UAV** | ROS, Multi-UAV coordination, Autonomous UAV navigation, Ground-station coordination |
| **Computer Vision & AI** | YOLO, Object detection, Aerial image processing, Custom dataset annotation, Model training and fine-tuning, Real-time inference |
| **Localization** | Triangulation-based geotagging, Ground-plane assumption, Geographic target localization |
| **Path Planning** | Shortest-path optimization, Multi-target route planning, Autonomous mission planning |
| **Structures** | UAV airframe fabrication, Cane-grass bio-composite, Lightweight structures, Rapid prototyping |

---

## 🛠️ Skills Demonstrated

- Autonomous UAV systems
- Multi-UAV coordination
- Computer vision for aerial robotics
- YOLO-based object detection
- Dataset preparation and annotation
- AI model training and fine-tuning
- Real-time inference
- Vision-based localization
- Geometric triangulation
- Path planning and optimization
- ROS-based robotic-system integration
- UAV system integration
- Lightweight composite structures
- Sustainable UAV fabrication
- Real-world outdoor validation

---

## 📂 Repository Structure


---

## 📂 Related Projects

- **[Surveillance & Reconnaissance Drone](https://github.com/kshitizgaero/Surveillance-Reconnaissance-Drone)** – Autonomous quadcopter with 500g payload, Pixhawk-based
- **[RC Aircraft & UAV Projects](https://github.com/kshitizgaero/rc-projects)** – Portfolio of all RC aircraft, drones, and hovercraft
- **[Motor Thermal Runaway Prediction](https://github.com/kshitizgaero/Motor-Thermal-Runaway-Prediction)** – ML for UAV propulsion monitoring
- **[Drone Stabilization with RL](https://github.com/kshitizgaero/Drone-Stabilization-Foundation-RL)** – RL for drone attitude control

---

## 🔗 Connect

- **LinkedIn:** [linkedin.com/in/kshitiz-gupta-090a7918b](https://www.linkedin.com/in/kshitiz-gupta-090a7918b)
- **GitHub:** [github.com/kshitizgaero](https://github.com/kshitizgaero)

---

*"Aerospace is not just a field—it's a passion for pushing boundaries."*
