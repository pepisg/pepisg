# Pedro Gonzalez

## **TL;DR**

**I build and deploy robots at robot.com**

<p align="center">
  <img src="img/tldr_collage_v3.jpg" width="100%" alt="Kiwibot production line, R-noid humanoid, GXO cargobot field test at Intel Hillsboro, Lynx M20 quadruped in Shenzhen, Dexmate Vega evaluation in Fremont, indoors and outdoors">
</p>

### Tech stack

Through my years in the industry, I've dealt with:

<table>
<tr><td width="50%"><img src="img/table/rnoid_loading_orders.webp" width="100%" alt="End to end manipulation"></td><td width="50%"><b>End to end manipulation</b><br><br>The full data collection to autonomy pipeline, with open source models and closed source ones (Physical Intelligence)</td></tr>
<tr><td width="50%"><img src="img/table/dexmate_vega_head.jpg" width="100%" alt="Classical robotics"></td><td width="50%"><b>Classical robotics</b><br><br>Motion planning for robot arms: Autonomy in the good old way</td></tr>
<tr><td width="50%"><img src="img/table/gxo_sunset.jpg" width="100%" alt="Mobile robot navigation"></td><td width="50%"><b>Mobile robot navigation</b><br><br>Deploy autonomy in a fleet of 500 commercial robots. Supercharged by nav2.</td></tr>
<tr><td width="50%"><img src="img/table/sf_lidar_rig.jpg" width="100%" alt="State Estimation"></td><td width="50%"><b>State Estimation</b><br><br>Make robots know where they are.</td></tr>
<tr><td width="50%"><img src="img/table/roscon_toronto.jpg" width="100%" alt="Perception"></td><td width="50%"><b>Perception</b><br><br>Turn sensor data into a useful representation for autonomy.</td></tr>
<tr><td width="50%"><img src="img/table/m20_fisheye.jpg" width="100%" alt="Software Development"></td><td width="50%"><b>Software Development</b><br><br>Before AI was a thing, I wrote C++ and python code for ROS2, Dockerfiles, CUDA kernels. At this point though, does it even make sense to be proficient in X or Y language? The truth is that nowadays I bring my experience and good taste, and agents write all my code.</td></tr>
</table>

Beyond my tech stack, I can speak to:

<table>
<tr><td width="50%"><img src="img/table/gxo_team.jpg" width="100%" alt="Robot deployments"></td><td width="50%"><b>Robot deployments</b><br><br>Work on site, with customers, to deploy autonomy in production environments. Scale to 100s of robots.</td></tr>
<tr><td width="50%"><img src="img/table/orders_distance_time_scatter.png" width="100%" alt="Metrics and observability"></td><td width="50%"><b>Metrics and observability</b><br><br>One robot out of 500 crashed on a sunday night. Produce a detailed postmortem and a plan to fix the failure.</td></tr>
<tr><td width="50%"><img src="img/table/ccb_tech_day_hand.jpg" width="100%" alt="Leadership and planning"></td><td width="50%"><b>Leadership and planning</b><br><br>Put on the business hat to decide which features are worth building. Coordinate a team to ship the features and monitor their impact on the fleet.</td></tr>
<tr><td width="50%"><img src="img/table/whale_dynamics.jpg" width="100%" alt="Supplier Relationships"></td><td width="50%"><b>Supplier Relationships</b><br><br>Speak direclty to (mostly american and chinese) suppliers. Manage their customer support and warranty.</td></tr>
</table>

### Timeline

<details open>
<summary><b>robot.com</b> · 2026 – today</summary>

<p align="center"><img src="img/timeline/robotcom_yam_pusht.webp" width="49%" alt="robot.com 2026 – today"> <img src="img/timeline/robotcom_m20_stairs.webp" width="49%" alt="robot.com 2026 – today"></p>

</details>

<details>
<summary><b>Kiwibot</b> · 2024 – 2025</summary>

<p align="center"><img src="img/timeline/kiwibot_gxo_intel.webp" width="19%" alt="GXO cargobot at Intel"> <img src="img/timeline/kiwibot_howard.webp" width="19%" alt="Howard University"> <img src="img/timeline/kiwibot_sf_tech.webp" width="59%" alt="Autonomy stack in San Francisco"></p>

</details>

<details>
<summary><b>Kiwibot</b> · 2021 – 2023</summary>

<p align="center"><img src="img/timeline/kiwibot_ces_atlas.jpg" width="49%" alt="Kiwibot 2021 – 2023"> <img src="img/timeline/kiwibot_lmu.jpg" width="49%" alt="Kiwibot 2021 – 2023"></p>

</details>

<details>
<summary><b>SAMCO Ingeniería</b> · 2020</summary>

<p align="center"><img src="img/timeline/samco_pittsburgh_team.jpg" width="60%" alt="SAMCO Ingeniería 2020"></p>

</details>

<details>
<summary><b>EIA University</b> · 2016 – 2021</summary>

<p align="center"><img src="img/timeline/eia_robotex_2019.jpg" width="32%" alt="EIA University 2016 – 2021"> <img src="img/timeline/eia_lidar_rig.jpg" width="32%" alt="EIA University 2016 – 2021"> <img src="img/timeline/eia_line_follower.jpg" width="32%" alt="Line follower robot, JLCPCB board"></p>

</details>

## Publications and patents

**Talks**
- [Nav2 Semantic & Ground Segmentation for Contextual Cross-Environment Navigation](https://vimeo.com/1235288869), ROSCon Global 2026, Toronto

**Patents**
- [US20240219200A1](https://patents.google.com/patent/US20240219200A1): System and Method for Mapping and Routing for Robotic Last-Mile Delivery Infrastructure
- [US20240264603A1](https://patents.google.com/patent/US20240264603A1): Assisted Navigation System for Assisted Automation of Mobile Robots

**Open source**
- [R-KNav dataset](https://huggingface.co/datasets/robotcom/R-KNav_dataset): real-world sidewalk navigation data from the R-Kiwi fleet ([announcement](https://www.linkedin.com/pulse/presenting-r-knav-dataset-fomo-challenge-robot-com-fivhf/))
- [semantic_segmentation_layer](https://github.com/kiwicampus/semantic_segmentation_layer): Nav2 costmap layer for semantic segmentation ([tutorial](https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_semantic_segmentation/navigation2_with_semantic_segmentation/))
- [nav2_gps_waypoint_follower](https://github.com/ros-navigation/navigation2/pull/2814): GPS waypoint following in Nav2 ([tutorial](https://docs.nav2.org/rolling/tutorials/general_tutorials/navigation2_with_gps/navigation2_with_gps/))
- [Nav2 contributions](https://github.com/ros-navigation/navigation2/pulls?q=is%3Apr+author%3Apepisg+is%3Amerged): Theta\* planner, MPPI, BT navigator and waypoint follower fixes
