# Autonomous Navigation in ROS 2: Architecture and Components of Nav2

## Educational Overview

After a brief introductory phase of informal dialogue in the classroom with the students (concerning logistical details and the use of on-screen tools), the lecture introduces the fundamental concepts of **Autonomous Navigation** applied to mobile robotics using **ROS 2** and the **Nav2 (Navigation 2)** framework, with the aim of preparing students for practical use in simulation on TurtleBot and the related hands-on exercise.

The key concepts covered in the first part of the lecture include:

* **Concept of Navigation and Navigation Stack:** Autonomous navigation does not consist merely of moving from one point to another, but integrates environmental perception, localization, mapping, and planning while respecting the robot's geometry and constraints. **Nav2** represents a complete and modular navigation stack for ROS 2.
* **Server Architecture and Control via Actions:** The core of Nav2 is coordinated by the **BT Navigator (Behavior Tree Navigator)**, which orchestrates four main servers exposed through action interfaces:
  * **Global Planner (Planner):** Computes a feasible and optimal path from the current position to the *goal*, operating on a global scale and on a static map (for example via *NavFn*), without handling dynamic obstacles.
  * **Controller or Local Planner:** Operates in a local window around the robot to directly generate velocity commands, respecting kinematic constraints and avoiding imminent collisions with dynamic obstacles (for example via *MPPI*).
  * **Smoother:** Regularizes and smooths the generated trajectories, reducing sharp corners and geometric irregularities.
  * **Behavior Server:** Manages **Recovery Behaviors** when the robot gets stuck or navigation fails.
* **Environment Representation via Costmap:** To perceive the surrounding space, the servers rely on a 2D grid whose cost values indicate the hazard level of each cell. The costmap uses a layered architecture divided into a **Static Layer**, an **Obstacle Layer** fed by sensors for dynamic elements, and an **Inflation Layer** that expands obstacles with decreasing costs. A distinction is also made between the **Global Costmap** and the **Local Costmap**, the latter fixed to the robot's movement.
* **Localization:** When placed in the map, the robot does not know its initial pose; to determine it and close the transformation chain starting from the robot's central reference frame (*base_link*), probabilistic approaches such as **AMCL (Adaptive Monte Carlo Localization)**, based on a **Particle Filter**, are typically used.

---

### Introduction to Autonomous Navigation and the Nav2 Framework

**Autonomous navigation** for a mobile robot does not simply consist of moving from a point $A$ to a point $B$. Navigating intelligently means perceiving the surrounding environment, understanding one's own *shape*, and examining the kinematic and dynamic constraints of the system. While moving, the robot must localize itself, avoid sudden obstacles, and plan optimal paths.

In **ROS 2 (Robot Operating System 2)**, the default reference for managing the entire *Navigation Stack* is **Nav2**. 

Nav2 is a modular framework designed to coordinate perception, planning, and control of the robot.

---

### Internal Architecture of Nav2: The Main Servers

Nav2 is based on a distributed server architecture. Central coordination is entrusted to the **BT Navigator** (*Behavior Tree Navigator*), a behavior tree that manages the high-level logic flow and communicates with four specialized servers via **ROS 2 Actions**.

In practical application (for example using the educational robot *TurtleBot*), you will not interface directly with the individual sub-servers: the BT Navigator will manage the sequence of calls. However, it is essential to understand the role of each module.

```mermaid
flowchart TD
    BTN["BT Navigator<br/>(Behavior Tree)"] -->|"Action Call"| GP["Global Planner<br/>(Planner Server)"]
    BTN -->|"Action Call"| LP["Controller / Local Planner<br/>(Controller Server)"]
    BTN -->|"Action Call"| SM["Smoother<br/>(Smoother Server)"]
    BTN -->|"Action Call"| BS["Behavior Server<br/>(Behavior Server)"]

    CM["Costmap<br/>(Costmap)"] --> GP
    CM --> LP
    CM --> SM

    LP -->|"Velocity Commands $cmd\_vel$"| ROBOT["Robot / Mobile Base"]

    style BTN fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
    style CM fill:#4a7c59,stroke:#2d4c36,stroke-width:2px,color:#fff
    style ROBOT fill:#d9534f,stroke:#a94442,stroke-width:2px,color:#fff
```

#### 1. Global Planner (*Global Planner / Planner Server*)
* **Purpose**: Computes the *full path* from the robot's current position to the target position (*goal*) on the map.
* **Time horizon**: *Long horizon*.
* **Characteristics**: Works on a static map. Computes a feasible and optimal trajectory, **but does not handle dynamic obstacles**.
* **Typical algorithms**: `NavFn` (based on Dijkstra/modified Dijkstra), $A^*$.

> **Key Concept**: The Global Planner ignores everything moving in real time in the environment (people, other robots). Its sole task is to find the best theoretical path based on the known static map.

#### 2. Controller / Local Planner (*Controller Server / Local Planner*)
* **Purpose**: Generates instantaneous velocity commands sent to the motors (on the `$cmd\_vel$` topic) to track the global path and avoid sudden obstacles.
* **Time horizon**: Short range (*small local window*).
* **Characteristics**: Respects the kinematic constraints of the robot (e.g., maximum acceleration, steering limits) and avoids imminent collisions with dynamic obstacles.
* **Typical algorithms**: `MPPI` (*Model Predictive Path Integral*), `TEB` (*Timed Elastic Band*), `DWB`.

#### 3. Path Smoother (*Smoother Server*)
* **Purpose**: Receives the trajectory generated by the Global Planner and smooths out its geometric irregularities.
* **Characteristics**: Reduces sharp angles and sudden changes in direction to make the movement smooth and efficient for the robot's motors.

#### 4. Behavior Server (*Behavior Server / Recovery Behaviors*)
* **Purpose**: Handles failure or stall situations (*robot stuck*).
* **Characteristics**: If the robot ends up in a dead-end area or the planner fails, this server executes recovery actions (*recovery actions*) such as spinning in place (*spin*), backing up (*backup*), or resetting the costmap.

---

### Environment Representation: The Costmap (*Costmap*)

All the described servers require a spatial representation of the world to operate. In Nav2, this representation is called the **Costmap**.

The Costmap is a two-dimensional grid in which each cell is assigned a numerical value (cost) indicating how "dangerous" or "costly" it is for the robot to traverse that specific portion of space.

```mermaid
flowchart LR
    SL["Static Layer<br/>(Walls and fixed obstacles)"] --> CS["Final Costmap"]
    OL["Obstacle Layer<br/>(Real-time sensor data)"] --> CS
    IL["Inflation Layer<br/>(Cost decay around obstacles)"] --> CS

    style CS fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
```

#### Layered Structure of the Costmap
The Costmap is formed by superimposing different layers (*layers*):

1. **Static Layer**: Contains the immovable obstacles of the environment (walls, pillars), obtained from the map provided to the robot.
2. **Obstacle Layer**: Continuously updated via real-time sensor data (LiDAR, Depth Camera). Detects unexpected or dynamic obstacles.
3. **Inflation Layer**: Propagates risk around obstacles. Cells directly occupied by the obstacle have maximum cost; the cost decays as distance increases, taking the robot's dimensions into account to avoid collisions with its footprint (*footprint*).

#### Global Costmap vs Local Costmap
* **Global Costmap**: Covers the entire map of the environment. It is used by the *Global Planner* to compute the long-range route.
* **Local Costmap**: A moving window centered on the robot that moves along with it. It is used by the *Controller* for rapid obstacle avoidance.

---

### Localization and Reference Frame Tree (TF Tree)

When a robot is placed in an environment, it does not know its position within the map a priori. It is therefore necessary to run the **Localization** algorithm.

#### AMCL (*Adaptive Monte Carlo Localization*)
The standard localization method in Nav2 is **AMCL**, a probabilistic algorithm based on a **Particle Filter**. AMCL hypothesizes thousands of possible robot positions (particles) and updates them at every time step by comparing LiDAR readings against the known map.

> **Key Concept**: AMCL strictly requires manual initialization of the first position (*Initial Pose*). Once the initial estimate is set, AMCL autonomously maintains and refines localization during navigation.

#### Reference Frame Chaining (*TF Tree*)
To navigate consistently, the chain of kinematic transformations between the various reference frames (*frames*) must remain closed and explicit:

1. `base_link`: The reference frame rigidly attached to the robot (usually positioned at the geometric center or on the wheel axis).
2. `odom` (*Odometry*): The reference frame of the motion origin. Computed via encoders or IMU. It is continuous and very accurate in the short term, but subject to drift (*drift*) over time.
3. `map`: The fixed global reference frame in the world.

The mathematical relationship between the poses is expressed by the transformation chain:

$$\mathbf{T}_{\text{map} \rightarrow \text{base\_link}} = \mathbf{T}_{\text{map} \rightarrow \text{odom}} \cdot \mathbf{T}_{\text{odom} \rightarrow \text{base\_link}}$$

```mermaid
graph LR
    map["map<br/>(Global Map)"] -->|"Computed by AMCL"| odom["odom<br/>(Odometry)"]
    odom -->|"Computed by Encoders/IMU"| base_link["base_link<br/>(Robot Center)"]

    style map fill:#2b5c8f,stroke:#1b3857,stroke-width:2px,color:#fff
    style odom fill:#4a7c59,stroke:#2d4c36,stroke-width:2px,color:#fff
    style base_link fill:#d9534f,stroke:#a94442,stroke-width:2px,color:#fff
```

* The robot's odometry continuously provides the transformation $\mathbf{T}_{\text{odom} \rightarrow \text{base\_link}}$.
* The **AMCL** algorithm computes the corrective transformation $\mathbf{T}_{\text{map} \rightarrow \text{odom}}$, absorbing odometric drift and anchoring the robot's position to the global map.

*(Note: If a prior map of the environment is not available, localization cannot rely on AMCL; in that case, **SLAM** - Simultaneous Localization and Mapping techniques are used.)*

---

### Navigation Practice, Pose Management, and Exercise Explanation

To enable a robot to navigate autonomously within a mapped environment using the **Nav2** navigation stack in ROS 2, the fundamental workflow is structured into three main phases:
1. Initializing the robot's pose on the map.
2. Sending the target destination (*Goal Pose*) via the Action interface.
3. (Optional) Direct kinematic control bypassing the planning servers.

---

### Robot Pose Initialization on the Map (Map Pose Initialization)

Before any path planning algorithm can be started, it is essential to initialize the localization module. The standard localization system used in Nav2 is **AMCL** (*Adaptive Monte Carlo Localization*).

If AMCL does not know the approximate initial position of the robot within the global map, the kinematic transform chain (in particular, the transform from the global reference frame `$map$` to the odometric reference frame `$odom$`) is not properly defined. Consequently, sensor data (e.g., *Laser Scan* from LiDAR) and the *Local Costmap* cannot align properly with the *Global Costmap*.

```mermaid
flowchart TD
    A["User Node / RViz"] -->|"/initialpose<br/>geometry_msgs/msg/PoseWithCovarianceStamped"| B["AMCL Node"]
    B -->|Computes and publishes| C["TF: map -> odom"]
    C --> D["Sensor Data Alignment<br/>(LaserScan, Local/Global Costmap)"]
    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style B fill:#fff3e0,stroke:#f57c00,stroke-width:2px
```

#### Initialization Topic Details
* **Topic:** `/initialpose` (exposed by the AMCL node).
* **Message Type:** `geometry_msgs/msg/PoseWithCovarianceStamped`.
* **Reference Frame (*Frame ID*):** Must be strictly set to the global map reference frame, usually `"map"`.

#### Key Concept: Initial Error Tolerance in AMCL
> **Warning:** If the initial pose provided to AMCL is **slightly inaccurate**, the particle-filter-based algorithm can self-correct as soon as the robot starts moving or collecting LiDAR scans, realigning the local map to the global one. If the initial pose is **completely wrong**, the filter diverges and a new pose estimate must be manually re-sent on `/initialpose`.

#### Methods for Setting the Initial Pose
1. **Graphical User Interface (RViz):** Using the *2D Pose Estimate* tool, clicking on the map where the robot is located and dragging the cursor to define its orientation.
2. **Command-Line Interface (CLI):** Directly publishing a message to the topic via `ros2 topic pub`:
   ```bash
   ros2 topic pub /initialpose geometry_msgs/msg/PoseWithCovarianceStamped "{header: {frame_id: 'map'}, pose: {pose: {position: {x: 1.0, y: 2.0, z: 0.0}, orientation: {w: 1.0}}}}"
   ```
3. **Programmed C++ Node:** Within the application, creating a *Publisher* that sends a message of type `PoseWithCovarianceStamped` as soon as the simulation environment is ready.

---

### Sending the Goal and Autonomous Navigation (Goal Pose & Autonomous Navigation)

Once the initial pose has been established, it is possible to command the robot to reach a target pose (*Goal Pose*). This operation does not occur via simple topic publishing, but leverages the ROS 2 **Action Server** paradigm to ensure asynchronous control, with cancellation capabilities and feedback monitoring.

The reference action is part of the `nav2_msgs` library and is managed by the **BT Navigator** (*Behavior Tree Navigator*) server.

#### Structure of the `NavigateToPose` Action

The `nav2_msgs/action/NavigateToPose` action interface is structured according to the standard three-section format (Goal, Result, Feedback):

$$\text{Action Interface: } \mathtt{nav2\_msgs/action/NavigateToPose}$$

* **Goal:**
  * `geometry_msgs/msg/PoseStamped pose`: The final pose expressed in the `$map$` frame (position coordinates $(x, y, z)$ and orientation expressed via quaternion $(q_x, q_y, q_z, q_w)$).
  * `string behavior_tree`: Identifier of the behavior tree (if empty, it uses the default one).
* **Result:**
  * Contains the final status (e.g., success code, error code in case of failure or unfindable path).
* **Feedback:**
  * Provides periodic updates during execution: current robot position, remaining distance to the target, elapsed time, and number of path recalculations performed.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Nodo C++ (Action Client)
    participant BT as BT Navigator (Action Server)
    Client->>BT: Send Goal (NavigateToPose)
    BT-->>Client: Goal Accepted / Rejected
    loop Durante il percorso
        BT-->>Client: Send Feedback (Distanza residua, Tempo)
    end
    BT-->>Client: Send Result (Success / Aborted)
```

#### Key Concept: Role of BT Navigator
> **Important:** When we send a navigation request via `NavigateToPose`, we do not need to interact directly with the Global Planner (*Planner*) or Local Controller (*Controller*) nodes. The **BT Navigator** node takes care of coordinating the entire execution chain (path generation, collision monitoring, and kinematic control). User code must act solely as an **Action Client**.

#### Methods for Sending the Goal
1. **From RViz:** Using the *Nav2 Goal* tool and marking the destination point along with its orientation on the map.
2. **From CLI:** Sending a goal via terminal:
   ```bash
   ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: 'map'}, pose: {position: {x: 2.0, y: 0.5, z: 0.0}, orientation: {w: 1.0}}}}"
   ```
3. **From C++ Code:** Implementing a `rclcpp_action::Client<nav2_msgs::action::NavigateToPose>` inside a dedicated node.

---

### Direct Velocity Control

In addition to the autonomous navigation workflow coordinated by Nav2, it is possible to take manual or direct control of the robot's mobility by sending velocity commands directly.

#### How the `/cmd_vel` Topic Works
By sending a message on the standard topic `/cmd_vel`, you completely bypass Nav2's planning and control servers (including the *costmap*-based collision avoidance systems).

* **Topic:** `/cmd_vel`
* **Message Type:** `geometry_msgs/msg/Twist` or `geometry_msgs/msg/TwistStamped`.
* **Reference Frame:** Velocity commands are **always** expressed with respect to the robot's local reference frame (e.g., `base_link` or `base_footprint`), not with respect to the global map `$map$`.

$$\mathbf{v}_{cmd} = \begin{bmatrix} v_x \\ v_y \\ v_z \end{bmatrix}_{base\_link}, \quad \boldsymbol{\omega}_{cmd} = \begin{bmatrix} \omega_x \\ \omega_y \\ \omega_z \end{bmatrix}_{base\_link}$$

#### Summary Comparison Between Control Modes

| Feature | Autonomous Navigation (`NavigateToPose`) | Direct Control (`/cmd_vel`) |
| :--- | :--- | :--- |
| **ROS 2 Interface** | Action Client/Server | Publisher/Subscriber (Topic) |
| **Reference Frame** | `$map$` (Global) | `base_link` / `base_footprint` (Local) |
| **Obstacle Avoidance** | Active (via local and global *Costmaps*) | Absent (Programmer's responsibility) |
| **Path Planning** | Computed and executed in real time | No high-level planning |

---

### Logical Flow of the Practical Exercise

The proposed exercise requires writing a C++ ROS 2 node that completes the positioning and simulated autonomous navigation cycle on TurtleBot3.

#### Implementation Requirements (Step by Step)

*Note: Step integrated with didactic clarity.*

1. **Environment Initialization:** 
   Launch the Gazebo simulation together with the Nav2 stack and verify via ROS 2 introspection commands that the servers for the `/navigate_to_pose` action and the `/initialpose` topic are active.
2. **Initial Pose Definition:** 
   In the C++ node, create a *Publisher* on the `/initialpose` topic. Construct a `geometry_msgs/msg/PoseWithCovarianceStamped` message, appropriately setting the `frame_id = "map"` and the initial coordinates of the TurtleBot3. Publish the message to synchronize AMCL.
3. **Creation of the `NavigateToPose` Action Client:** 
   Instantiate a client for the `nav2_msgs::action::NavigateToPose` action. Wait for the `BT Navigator` Action Server to be available.
4. **Goal Composition and Sending:** 
   Define the target pose ($x, y$ and quaternion orientation $\theta \to (q_z, q_w)$) in the `"map"` reference frame. Send the goal by setting the appropriate callbacks to handle the *Goal Response*, periodic *Feedback* (e.g., to monitor the distance to the target), and final *Result*.

---

In this concluding part of the lab session, verification and *troubleshooting* activities on a ROS 2 navigation and localization environment are addressed, focusing on the transform tree, pose initialization, and simulation management.

### Transform Tree Diagnostics (`TF2`) and Localization (`AMCL`)

During the system status check, the analysis begins by verifying the geometric transforms (*Transforms*, managed by the `TF2` package) and the `AMCL` localization node (*Adaptive Monte Carlo Localization*).

* **Transform graph inspection (`tf2_tools`):** using the `TF2` diagnostic tool, a PDF file is generated in the current folder representing the tree structure of the reference frames (*frames*).
  * *Practical tip:* if multiple PDF files generated in previous sessions are present in the folder, you must check the date or sequential number to make sure you open the most recent graph.
* **Anomaly found:** although the `AMCL` node is active, the transform connecting the map reference frame (`map`) to the rest of the robot's transform tree does not appear in the graph. Without this initial transform, the system is not localized with respect to the map.
* **Initial pose publishing (`initial pose`):** to unblock the initialization of `AMCL`, proceed by manually publishing the initial pose message on the corresponding topic from the terminal, using the reference command provided in the course slides.

### Managing Issues with the Visualizer (`RViz`)

During testing, the graphical interface of `RViz` (the 3D visualization tool in ROS) exhibits a freeze: when modifying parameters or opening topic dropdown menus, the display does not update properly.

* **Recovery procedure:** when `RViz` freezes, the first attempt consists of completely closing the process and relaunching it from a clean terminal to verify whether the topics become visible again.
* **Problem isolation:** to rule out that the failure to start the `map` transform depends on the visualizer, it is advisable to close `RViz`, publish the initial pose again directly from the terminal, and immediately regenerate the PDF with `tf2_tools`. If the transform is still missing from the PDF, the issue lies in the configuration or startup of the simulation/localization nodes rather than in the graphical interface.

> **Key Concept:** `RViz` is not essential to complete the exercise. It is strictly a visualization tool: the entire operating logic (active topics, published messages, and the `TF2` transform tree) can and must be verified directly from the terminal.

### Verification Workflow and Next Operational Steps

When the transform from the map still fails to initialize despite checks on the topics and on `AMCL`, the instructor suggests an incremental strategy to unblock development.

```mermaid
flowchart TD
    A["Generate PDF with tf2_tools"] --> B{"Is the transform from map missing?"}
    B -- "No" --> C["System localized: proceed with the code"]
    B -- "Yes" --> D["Verify that AMCL is active"]
    D --> E["Publish initial pose from terminal"]
    E --> F["Regenerate PDF excluding RViz"]
    F --> G{"Transform present?"}
    G -- "Yes" --> C
    G -- "No" --> H["Check Gazebo launch command / test via code"]

    classDef nodo fill:#f4f6f9,stroke:#3b5998,stroke-width:2px;
    classDef check fill:#fff8e1,stroke:#d97706,stroke-width:2px;
    class A,C,D,E,F,H nodo;
    class B,G check;
```

* **Incremental development via code:** instead of getting stuck on manual interaction with the graphical interface, it is useful to start writing the control node at least up to the pose initialization phase, verifying whether programmatically sending the message resolves the startup of localization.
* **Verification of the simulation launch (`Gazebo`):** if the problem persists, the next step consists of checking exactly how the simulation was started in `Gazebo` (the physics and environment simulator).
  * In this context, the distinction related to running in *headless* mode (without a visible graphical interface) is recalled, which is useful for keeping a lightweight simulation of sensors and physics active in the background without weighing down or complicating graphical rendering when not strictly necessary.

---

> [!NOTE]
> ### Exam Notes and Instructor Announcements
> - **Structure and format of the exam:** The instructor specified that the structure of the exam will be the same as the exercise proposed in class, namely characterized by missing parts (blanks/code with *gaps*) to be completed.