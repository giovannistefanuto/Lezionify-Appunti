# Map Representation and Path Planning in Mobile Robotics

## Didactic Overview

This lecture inaugurates the module dedicated to mapping and localization — known as **Simultaneous Localization and Mapping (SLAM)** — showing how information collected over time by a robot's sensors is integrated to build a representation of the environment.

The logical thread of the first part of the lecture revolves around the need to equip mobile robots with a map to solve the **Path Planning** problem, that is, the algorithmic computation of a sequence of poses or actions to reach a goal while avoiding obstacles and optimizing resources such as time or energy consumption.

The fundamental concepts introduced are:

* **Origin of the map and SLAM:** To plan a path, a map known a priori relative to the computation phase is required. This can be provided manually by the programmer (e.g., for a guide robot in a museum) or built autonomously by the robot during exploration via SLAM approaches (e.g., a domestic vacuum cleaner robot).
* **Metric Map vs. Topological Map:**
  * The **Metric Map** provides a quantitative representation in Euclidean space (layout, distances, angles, obstacles) independent of the robot's viewpoint, similar to a *bird's-eye view*.
  * The **Topological Map** offers a qualitative representation based on a graph that describes the connections and possible paths between places (like a subway map), neglecting exact distances.
  * **Key Concept (Asymmetry between representations):** From a metric map it is always possible to derive a topological map by discarding metric information; conversely, **it is not possible to reconstruct a metric map starting solely from a topological map**. The choice between the two depends on the task and the required optimization criterion.
* **Handling physical dimensions in the Configuration Space:** A real robot is not point-like, but has a non-zero physical footprint. **Key Concept:** To simplify planning on a metric map, obstacles are virtually enlarged by the characteristic dimension of the robot (for example, the radius of a circular robot). In this way, the robot can be mathematically modeled as a single point free to move in the space not occupied by the expanded obstacles.

---

### From the Robot Model to the Environment Representation

In the previous lectures we saw how to describe a robot through a mathematical model that relates the movement of the actuators (wheels or joints) to the actual displacement in the environment, and how the robot can perceive the surrounding situation thanks to its sensors. In addition to understanding how to manage the actions and controls to send to the robot, it is now necessary to understand how to integrate over time the information collected by the sensors to build and represent a **map**.

This topic serves as a bridge to a fundamental subject of mobile robotics that will be explored in depth in the upcoming lectures: **Simultaneous Localization and Mapping (SLAM)** (which the instructor introduces as *Simultaneous Mapping and Localization*). SLAM is the technique by which a robot builds the map of an unknown environment and, simultaneously, estimates its own position within it. Today, it is preferred to let the robot autonomously generate its own map through SLAM approaches rather than providing it with an already pre-built map.

---

### Why Maps Are Needed: Path Planning

A mobile robot, in order to reach its *goal*, must continuously answer an operational question: what is the sequence of *poses* — or, at a higher level, the sequence of actions — needed to arrive at the destination?

This activity is called **Path Planning**:
* The robot executes specific algorithms to **calculate** the best *path* or the best *trajectory* from a *starting point* to the *goal*.
* The computation must take *obstacle avoidance* into account and can optimize specific criteria, such as minimizing energy consumption or travel time.
* Just as happens when we visit a new city and consult a map on our phone to decide how to get around, the robot too cannot plan any movement without having a **representation of the environment**.

Maps can be obtained in two ways:
1. Provided a priori by a designer.
2. Built dynamically by the robot itself while localizing in the environment (via SLAM).

Furthermore, map creation and representation are closely tied to the robot's coordinates and therefore to a concept already encountered: the **Configuration Space**.

---

### Comparing Representations: Metric Maps and Topological Maps

When designing or building a map, the fundamental choice concerns the type of representation to adopt. There are two main approaches: **metric maps** and **topological maps**.

#### Metric Map
* **Quantitative nature:** provides the actual geometric *layout* of the environment in Euclidean space, preserving real measurements such as distances and angles.
* **Reference frame:** is based on **world coordinates**, within which obstacles, objects in the environment, the starting point and the *goal* are placed.
* **Viewpoint independence:** a metric map offers a kind of *bird's-eye view*, independent of the robot's instantaneous position and orientation.

#### Topological Map
* **Qualitative nature:** instead of describing the detailed geometry of the environment, it represents connectivity relationships and possible *routes* for the robot.
* **Graph structure:** describes how different places are connected, disregarding exact metric measurements.

#### How to Choose and the Relationship between the Two Models

To understand the practical difference between the two approaches and how to choose the most suitable one, the instructor proposes the analogy of visiting a new city:
* When we arrive in a city, we use two different maps: the **street map** (a metric map, in which distances are preserved) and the **subway map** (a topological map, which shows only which stations exist and how the lines intersect).
* **The choice depends on the planning objective:**
  * If we need to travel **on foot**, we need a metric map because we must assess the length of the journey.
  * If we travel **by train or subway**, a topological map is sufficient: covering $100\text{ m}$ or $500\text{ m}$ by train takes almost the same time and requires no effort, so metric distance is not the relevant criterion for planning the journey; only the connection between stations matters.

> **Key Concept — Asymmetry between Metric and Topological Maps**
> It is essential to remember that the transition between the two representations is **one-way**:
> * A **topological map** can always be derived from a **metric map**: topological information is already contained in the metric *layout* (albeit implicitly) and can be extracted by discarding information on distances, angles and directions.
> * The original metric map **cannot** be reconstructed from a **topological map** (which is essentially a graph), because the geometric information has been lost.

```mermaid
flowchart LR
    accTitle: Asymmetric Relationship between Metric and Topological Maps
    accDescr: A metric map yields a topological map by discarding geometric measurements, but the reverse is impossible.

    M["Metric Map<br>(Layout, distances, angles)"] -->|"Discarding distances and angles"| T["Topological Map<br>(Connectivity and route graph)"]
    T -.->|"Cannot reconstruct<br>the original geometry"| M

    style M fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style T fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

Once this basic distinction in map format is understood, the next step in *path planning* is to determine what additional information should be associated with the map to identify the sequence of poses leading to the final destination. *(A topic introduced at the end of the section and developed in the following part.)*

---

### From the Map to the Robot's Physical Footprint

In the context of *Path Planning*, the fundamental starting assumption is that the robot already has an **a priori map** of the environment. This map can have two distinct origins:
* **Provided beforehand by the user/programmer**: the typical case of service robots operating in structured or institutional environments (e.g., an autonomous guide in a museum, where the floor plan is stored in memory).
* **Built autonomously by the robot**: the typical case of domestic vacuum cleaner robots, which carry out a preliminary exploration and mapping phase of the apartment before starting their normal cleaning routines.

Regardless of how it is obtained, a nominal geometric map describes the coordinates of the physical obstacles present in the real world (for example walls, pillars and furniture).

However, an immediate geometric problem arises: **a real robot is not a dimensionless point**, but a rigid body with its own spatial extent and specific geometry. Managing the movement of an extended body within a space occupied by extended obstacles introduces considerable geometric complexity.

---

### The Dual Representation: Extended Body vs. Enlarged Obstacle

There are two conceptually dual approaches to handling collisions between the robot's outline and obstacles in the environment:

1. **Workspace Representation (Real World)**: The obstacle is considered with its actual dimensions and the robot with its real volume/polygon. In this case, checking for a collision means determining whether the intersection between two surfaces or volumes (e.g., two polygons) is nonempty.
2. **Configuration Space Representation (*C-space*)**: The robot is reduced to a single reference point (usually its geometric or kinematic center), and real obstacles are "inflated" by the size of the robot's footprint. The resulting obstacles are called **enlarged obstacles** or **configuration-space obstacles** (*C-obstacles* or *augmented obstacles*).

> **KEY CONCEPT: Point Reduction and Collision Testing**  
> Checking the geometric intersection between two polygons (*polygon-polygon intersection*) is computationally expensive and algorithmically complex.  
> Conversely, checking whether a single mathematical point $(x, y)$ lies inside an enlarged polygon (*point-in-polygon test*) is an extremely fast, standardized calculation.  
> For this reason, the fundamental practice in planning is to **reduce the robot to a point** and **transfer its geometric footprint to the obstacles**.

```mermaid
flowchart TD
    accTitle: Duality of Collision Detection
    accDescr: Comparison of collision checking in Workspace and C-Space.
    
    subgraph WS["Workspace (Real World)"]
        R1["Robot with extended outline"]
        O1["Obstacle at nominal size"]
        C1["Test: Polygon-Polygon Intersection<br/>(Computationally expensive)"]
        R1 --> C1
        O1 --> C1
    end

    subgraph CS["C-Space (Configuration Space)"]
        R2["Robot reduced to a single point (x, y)"]
        O2["Enlarged Obstacle (Augmented Obstacle)"]
        C2["Test: Point in Polygon<br/>(Computationally inexpensive)"]
        R2 --> C2
        O2 --> C2
    end
    
    style C1 fill:#f9d5e5,stroke:#333,stroke-width:2px
    style C2 fill:#d5e8d4,stroke:#333,stroke-width:2px
```

#### The Simple Geometric Case: Circular Robot
If the robot has isotropic geometry (for example, a circular vacuum cleaner robot with radius $r$), obstacle enlargement is uniform in all directions:
* The nominal wall or obstacle is expanded outward by a distance exactly equal to $r$.
* The robot is treated as a point coinciding with its center.
* As long as the robot's center point remains outside the enlarged area (often shown graphically with a dashed or colored boundary), the physical robot is guaranteed to be *collision-free*.

#### The Case of Nonsymmetric Geometry at a Fixed Orientation
If the robot has a polygonal shape (for example, a triangle) but its orientation is fixed (it cannot rotate and only performs pure translations along $x$ and $y$), the enlarged obstacle is obtained by sliding the perimeter of the robot's polygon along the obstacle's perimeter (a geometric operation formally known as the Minkowski sum).

---

### Orientation Dependence ($\theta$) and Three-Dimensional C-Space

When the robot is not circular and can rotate in place or change its angular orientation, the enlarged obstacle's footprint is not constant: **it depends on the robot's orientation angle $\theta$**.

Depending on the orientation:
* For a given value of $\theta$, the robot might pass between two obstacles without hitting them.
* For another value of $\theta$, the robot's extended outline collides with the obstacles even while keeping exactly the same center point $(x, y)$.

Consequently, the enlarged obstacle dynamically changes shape as $\theta$ changes. In configuration space with 3 degrees of freedom $\mathcal{C} = \mathbb{R}^2 \times S^1$, the coordinates are $(x, y, \theta)$:
* The C-space obstacle is no longer a simple flat 2D polygon, but a three-dimensional solid whose horizontal cross-section varies along the $\theta$ axis.
* Each two-dimensional cross-section at constant $\theta = \theta_0$ represents the enlarged obstacle's outline for that specific orientation.

```mermaid
flowchart LR
    accTitle: Handling Robot Orientation
    accDescr: Two strategies for handling rotation in obstacle configuration.
    
    A["Robot with variable orientation theta"] --> B["Conservative Approach (Maximum Envelope)"]
    A --> C["Full C-Space Approach (3D or Discretized)"]
    
    B --> B1["Circumscribed circle of radius R_max"]
    B1 --> B2["Very large static 2D obstacle"]
    B2 --> B3["Loss of solutions in narrow passages"]
    
    C --> C1["Obstacle varies with theta"]
    C1 --> C2["Multiple maps or volume (x, y, theta)"]
    C2 --> C3["Preserves all feasible trajectories"]
    
    style B fill:#ffe6cc,stroke:#d79b00,stroke-width:2px
    style C fill:#d5e8d4,stroke:#82b366,stroke-width:2px
```

#### Practical Strategies for Handling Orientation

1. **Maximum Circular Envelope (Conservative Approach)**:
   The entire robot is approximated by the smallest circumscribed circle of radius $R_{\max}$ that contains the robot under any rotation:
   $$R_{\max} = \max_{p \in \mathcal{A}} \|p - p_{\text{center}}\|$$
   * **Advantages**: The enlarged obstacle is fixed and independent of $\theta$. Planning takes place in a standard 2D space $(x, y)$.
   * **Disadvantages**: It is excessively conservative. If an elongated robot must pass through a narrow opening or doorway, the circular envelope will be too large, indicating a blocked passage even when a maneuver at a suitable orientation would allow it through.

2. **Three-Dimensional C-Space / Angular Discretization**:
   Orientation is discretized into a finite set of angles $\theta_i$ (or the continuous space $(x, y, \theta)$ is modeled directly).
   * The algorithm calculates a specific enlarged obstacle outline for each orientation.
   * It allows complex scenarios to be solved, such as the classic **Piano Mover's Problem**: a typical situation in which a bulky object (a piano or sofa) cannot pass through a corridor or doorway in its initial configuration, but requires a coordinated sequence of rotations and translations in three-dimensional configuration space to get through.

---

### Classical Path Planning Algorithms: Voronoi Maps and Graphs

We have seen that a fundamental trick for planning collision-free paths is to change the reference space: instead of reasoning in three-dimensional workspace or in six dimensions (6D) for complex objects such as a sofa or piano, we move to **Configuration Space**.

In this transformed space, the robot is reduced to a simple geometric point, while obstacles are appropriately enlarged by an amount equal to the robot's footprint.

> [!IMPORTANT]
> **Beware of excessive enlargement:** If we expand obstacles too much for safety, we risk eliminating valid passages. The path planner could therefore return a false negative, declaring that no solution exists (no free path) even though a valid configuration is available.

Once configuration space has been defined, suitable geometric representations are needed to apply efficient motion planning algorithms. Among the earliest historical approaches are **Voronoi Maps** and **Generalized Voronoi Graphs**, followed in modern systems by regular occupancy grids or trees obtained through recursive subdivision (quadtrees).

---

### Voronoi Maps and Polygonal Decomposition

The starting point is a geometric map of the environment (e.g., a floor plan with solid lines). The first step is to "grow" the obstacles by the robot's dimensions. The traversable free space is then the remaining white region.

A classical method for finding a way from a maze's entrance to its exit is **decomposition into complex polygons**:
1. A **corner detector** algorithm is used, which is particularly simple in environments formed by straight lines.
2. Opposite corners of the map are connected until the space has been completely divided into polygonal regions.

#### Strategies for Navigation across Polygons
* **Center of mass:** One strategy is to calculate the center of mass of each complex polygon and move the robot sequentially from one center of mass to the next. Staying close to these central points avoids collisions with boundaries.
* **Midpoint of connections:** A simpler solution is to calculate the midpoint of the connecting line between the corners encountered by the robot at each step.

The resulting path guarantees the absence of collisions because each intermediate goal is (at least ideally) equidistant from surrounding obstacles.

#### Limitations of Polygonal Voronoi Maps
Looking at the resulting path reveals obvious drawbacks:
* **Zigzag path (Jigsaw path):** The trajectory is far from optimal; the robot continuously moves right and left, making it very inefficient compared with a smooth curve.
* **Ambiguity in decomposition:** The rule for connecting opposite corners is not unique. There are multiple ways to divide the same environment, and stopping criteria must be set arbitrarily (when to stop creating connections).
* **Sensitivity to sensor noise:** In reality, walls are not perfect and corners are not sharply defined. Real sensors introduce noise and incorrect measurements, generating a multitude of false corners that make automatic on-the-fly decomposition extremely unstable and unreliable.

---

### The Path Relaxation Technique

To correct the zigzag path generated by midpoints, a secondary technique called **Path relaxation** is applied.

* **The principle:** Imagine the piecewise-linear path as a taut elastic thread. If we "pull" the thread, the intermediate points move.
* **The result:** The path gradually shifts until it touches the obstacles. Even though we pass very close to the obstacles, the contact point is mathematically safe (collision-free). This produces a much straighter, more efficient trajectory.

However, generating this initial polygonal division remains computationally demanding, encouraging research into different solutions.

---

### Voronoi Graphs

A direct evolution that preserves the underlying idea is the use of **Voronoi Graphs**.

A Voronoi graph is a topological map in which the environment is represented by a set of points **equidistant from surrounding obstacles**.

```mermaid
flowchart LR
    A["Obstacle A"] -->|“Locus of equidistant points”| C["Voronoi Graph (Centerline)"]
    B["Obstacle B"] -->|“Equidistance”| C
    C --> D["Graph Nodes (Junctions)"]
    D --> E["Safe Robot Navigation with Laser Range Finder"]

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#bbf,stroke:#333,stroke-width:2px
    style D fill:#ff9,stroke:#333,stroke-width:2px
    style E fill:#bfb,stroke:#333,stroke-width:2px
```

* **In simple corridors:** The Voronoi graph reduces to the straight centerline running exactly halfway between the two parallel walls (the locus of points with equal minimum distance from both sides).
* **With multiple obstacles:** The geometric structure branches, forming nodes at the points where equidistance lines meet.

Using a distance sensor (such as a *laser range finder*), the robot can measure distances from surrounding objects in real time and move easily along these centerlines of the graph.

---

### Occupancy Grids and Hierarchical Representations

One of the most widely used techniques in motion planning and graph navigation is the use of **occupancy grids**.

These are regular grids superimposed on the geometric map of the environment. Each grid element represents a "pixel" (in the 2D case) of the image representation, defined by a specific spatial resolution that determines the size of each pixel.

An important aspect is that occupancy grids are used not only in the robot's real Cartesian space (workspace or *world space*), but also as a discrete representation of **configuration space**, effectively bridging continuous and discrete representations.

#### Occupancy Information and Resolution Management

These structures are called *occupancy grids* (rather than simply grids or grid maps) because each cell carries information beyond its $(X, Y)$ coordinates: the cell stores an **occupancy** state, indicating whether an obstacle is present in that particular region.

* **Pay attention to resolution:** The size of a grid cell may be greater than the minimum obstacle size. In this situation, the obstacle occupies only part of the cell. However, because the grid size is fixed, **any cell that is even partially occupied must be considered entirely occupied**.
* **Fundamental distinction:** This behavior does **not** correspond to *obstacle enlargement*. It is simply an effect of the grid's finite resolution. If a partially occupied cell were considered "free", the robot would risk colliding with the obstacle precisely in that occupied fraction of the cell.

The information associated with each cell can be:
1. **Binary:** A Boolean value ($0$ or $1$) depending on whether the cell is free or occupied.
2. **Probabilistic:** In real applications, obstacles can be dynamic (they move), and sensor readings can be affected by noise. This leads to **probability occupancy grids**. When an obstacle is first detected at a position, it is assigned a low occupancy probability. If the sensor detects an obstacle at the same position again on subsequent passes, the map is updated by increasing the probability that the cell is actually occupied.

#### Grid Navigation: The Wavefront Algorithm

An occupancy grid can be viewed as a graph in which each element (node) is connected to its neighbors. This makes it possible to implement simple algorithms for navigation between points, such as the **Wavefront algorithm**.

The algorithm works as follows:
* Start from the destination (the robot's *goal*), assigning it a cost of $0$.
* Examine its immediate neighbors, assigning them a cost of $1$ (the number of moves needed to reach the goal).
* Proceed iteratively outward, assigning increasing costs ($2$, $3$, etc.) to all grid nodes, obtaining a travel-cost map from any position to the destination.

#### Limitations of Traditional Occupancy Grids

Despite their widespread use, fixed-resolution grids have some critical limitations:
1. **Fixed quantization and memory trade-off:** To navigate narrow spaces without losing passages, the grid must have a very fine resolution (small cells). However, extending an extremely fine grid across large environments requires an enormous amount of RAM and computational resources.
2. **Digitalization bias:** If the walls or boundaries of the environment are not perfectly aligned with the grid axes (for example, if the grid is rotated relative to the walls), quantization becomes extremely inefficient, wasting a large amount of space and reducing representation accuracy.

---

### Quadtrees

To overcome the limitations of fixed-resolution grids, **Quadtrees** are used. This is a technique for **dynamic pixelization of space**, using grids with elements of different sizes based on recursive subdivision into smaller cells.

```mermaid
flowchart TD
    A["Large cell (Partially occupied)"] --> B["Quadrant 1 (Free)"]
    A --> C["Quadrant 2 (Free)"]
    A --> D["Quadrant 3 (Partially occupied)"]
    A --> E["Quadrant 4 (Occupied)"]
    D --> F["Subquadrant 3.1"]
    D --> G["Subquadrant 3.2"]
    D --> H["Subquadrant 3.3"]
    D --> E2["Subquadrant 3.4"]

    style A fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#ff9,stroke:#333,stroke-width:2px
```

#### How a Quadtree Works

* Start by representing the environment with a very coarse initial quantization (one large cell).
* If a cell is **completely free** or **completely occupied**, leave it as it is (the cell becomes a leaf of the tree).
* If a cell is **partially occupied** by an obstacle, it is **divided into four equal subcells** (hence the name *Quadtree*).
* The occupancy test is repeated recursively for each of the four new quadrants. Subdivision continues until the desired minimum resolution is reached.

**Main advantages:** In completely empty areas or areas without complex obstacles, the Quadtree retains large cells, drastically reducing memory usage and computational cost (moving between points in an empty space requires only a few transitions between large cells). In complex areas, the grid automatically becomes finer, ensuring passage.

---

### Octrees

When path planning or environment representation must take place in three-dimensional space ($3D$ — a common operation in $3D$ data processing), the three-dimensional equivalent of the Quadtree is called an **Octree**.

#### How an Octree Works

* Start with an initial three-dimensional volume (a large cube or "$3D$ pixel") associated with a given resolution.
* Check the volume's occupancy state with respect to the object:
  * If the volume is completely empty or completely full, stop (the node becomes a leaf of the tree).
  * If the volume is **partially occupied**, the cube is **divided into eight smaller cubes** ($2 \times 2 \times 2$).
* Repeat the test recursively for each of the eight new subelements, generating a tree structure in which each node has exactly eight branches (*eight sons*).

---

### Advanced Three-Dimensional Representations for Robotics

In mobile robotics and manipulation, robots operate in a three-dimensional environment ($3\text{D}$). To avoid obstacles or interact with objects, it is essential to build $3\text{D}$ models of the surrounding space. There are several data structures for representing $3\text{D}$ space, each with specific advantages and disadvantages.

---

### OctoMap and Octrees ($3\text{D}$ Octrees)

One of the most widely used dynamic structures for representing large $3\text{D}$ environments is **OctoMap**, a framework based on the **Octree** data structure.

*   **Operation:** A $3\text{D}$ space is recursively divided into 8 subvolumes (octants).
*   **Probabilistic Model:** Each leaf node of the tree is assigned a probability $P(\text{occupato}) \in [0, 1]$, expressing the degree of certainty about the occupancy of that particular volume of space.
*   **Advantages:** Extremely memory-efficient for representing very large environments or compact empty spaces.
*   **Disadvantages:** Updating the data structure is complex and computationally expensive, especially with dynamic objects or when integrating measurements perceived from different viewpoints.

---

### Point Clouds

The **Point Cloud** is currently the most common $3\text{D}$ representation, generated directly by depth sensors such as $3\text{D}$ cameras (RGB-D) and LiDAR sensors.

A point cloud is an unordered set of points described by their continuous spatial coordinates:

$$\mathbf{p}_i = \begin{bmatrix} x_i \\ y_i \\ z_i \end{bmatrix} \in \mathbb{R}^3$$

In addition to geometric coordinates, each point can be associated with additional information. The most common addition is the RGB color channel, producing an extended vector $\mathbf{p}_i = [x_i, y_i, z_i, R_i, G_i, B_i]^T$.

```mermaid
flowchart LR
    Sensore["3D Sensor (RGB-D / LiDAR)"] --> P3D["Geometric Coordinates (x, y, z)"]
    Sensore --> PColor["Color / Spectral Information (R, G, B)"]
    P3D --> PC["Point Cloud"]
    PColor --> PC
    
    style Sensore fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style PC fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

#### Why Include Color or Other Attributes?
1.  **Human Interpretability:** Makes the $3\text{D}$ model immediately understandable to human operators.
2.  **Recognition by the Robot:** Allows the robot to identify an object's type through its reflectance or visual appearance as well as its geometric shape.
3.  **Multispectral Extensions:** Information from other wavelengths, such as infrared (IR) or ultraviolet (UV), can be stored.

#### Advantages and Disadvantages of Point Clouds

*   **Advantages:**
    *   **No Quantization:** There is no spatial discretization; accuracy is limited only by the sensor's resolution.
    *   **Mapping Large Areas:** Successive point clouds can be accumulated and aligned (*stitching*) through registration algorithms (e.g., ICP), creating large, coherent maps.
*   **Disadvantages:**
    *   **Memory Requirements Not Predetermined:** The required memory cannot be estimated in advance.
    *   **No Free-Space Information:** A point cloud represents only the surfaces hit by the sensor's rays; it **does not explicitly distinguish between *free space* and *unexplored space***.

---

> ### KEY CONCEPT: Modeling Unexplored Areas in Robotic Navigation
> When a robot navigates an unknown environment, an *Occupancy Grid* must do more than classify space as *Free* or *Occupied*. For correct exploration, it is essential to formally handle an additional state: **Unexplored / Unknown**.
>
> Initially, the map is allocated with all cells outside the initial range set to *Unexplored*. During movement, the sensor's maximum range ($R_{\max}$) defines the boundary between what has been checked and what remains unknown.

```mermaid
flowchart TD
    A["Sensor Ray (e.g., LiDAR)"] --> B{"Measured distance d relative to R_max"}
    B -- "d < R_max (Along the ray)" --> C["Cell: FREE"]
    B -- "d = R_hit (Obstacle hit)" --> D["Cell: OCCUPIED"]
    B -- "d > R_max (Beyond maximum range)" --> E["Cell: UNEXPLORED"]

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style C fill:#c8e6c9,stroke:#388e3c,stroke-width:2px
    style D fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
    style E fill:#fff9c4,stroke:#fbc02d,stroke-width:2px
```

#### Exploration Dynamics
1.  **Initialization:** The robot is at the origin of the reference frame. Nearby cells within the sensor's range are classified as *Free* or *Occupied*.
2.  **Perceptual Horizon:** Cells located exactly at the range limit $R_{\max}$ mark the exploration boundary and remain labeled *Unexplored*.
3.  **Progress:** As the robot moves toward boundary regions, its perceptual horizon shifts, progressively turning *Unexplored* cells into *Free* or *Occupied* cells.
4.  **Usefulness:** This distinction allows planning algorithms (such as the **Wavefront** algorithm, which will be discussed in upcoming lectures) to guide the robot autonomously toward the map boundaries to complete coverage of the environment.

---

### $3\text{D}$ Voxel Grids (3D Voxel Grids)

A **$3\text{D}$ Voxel Grid** is the direct three-dimensional extension of $2\text{D}$ occupancy grids. Space is discretized into regular volumetric elements of fixed size called **voxels** (volumetric pixels).

```mermaid
stateDiagram-v2
    [*] --> DiscretizzazioneSpazio
    DiscretizzazioneSpazio --> AllocazioneMemoria: Dimensione Griglia Fissa (Nx x Ny x Nz)
    AllocazioneMemoria --> AccessoDati: Indicizzazione Diretta O(1)
    AllocazioneMemoria --> ErroreQuantizzazione: Risoluzione Voxel Fissa
```

#### Main Characteristics

*   **Constant Access Time $O(1)$:** Given a generic coordinate $(x, y, z)$, the corresponding voxel index $(i, j, k)$ in memory is calculated immediately using the spatial resolution $\Delta$:
    
    $$i = \left\lfloor \frac{x}{\Delta} \right\rfloor, \quad j = \left\lfloor \frac{y}{\Delta} \right\rfloor, \quad k = \left\lfloor \frac{z}{\Delta} \right\rfloor$$

*   **Disadvantage - High Memory Usage:** Unlike point clouds, the entire environment volume $N_x \times N_y \times N_z$ must be estimated and preallocated from the start. For large environments, the required memory grows cubically, $O(L^3)$.
*   **Disadvantage - Discretization Error (Quantization):** Because voxel size is fixed, even if an obstacle occupies only a tiny portion of a voxel's volume, the entire voxel is considered completely *Occupied*.

---

### Comparative Overview of $3\text{D}$ Representations

| Property | *Point Cloud* | $3\text{D}$ Voxel Grid (*Voxel Grid*) | Octree (*OctoMap*) |
| :--- | :--- | :--- | :--- |
| **Spatial Discretization** | None (continuous coordinates) | High (fixed voxel size) | Adaptive (variable node size) |
| **Access Time** | Slow / Nonuniform | Immediate $O(1)$ | Logarithmic $O(\log N)$ |
| **Memory Usage** | Variable (depends on recorded points) | High (initial cubic allocation) | Very efficient (compressed empty spaces) |
| **Handling Unexplored Space** | Not natively supported | Possible (with an additional state) | Natively supported |
| **Dynamic Updates** | Simple (through accumulation/alignment) | Immediate | Expensive restructuring computation |

---

### 2.5D Maps or Elevation Maps (2.5D Maps / Elevation Maps)

An initial alternative to full three-dimensional maps — considerably simpler and much lighter in memory usage — is the **2.5D Map**, often also called an **Elevation Map**.

#### How the Representation Works
The basic idea is to start with a conventional two-dimensional grid with horizontal coordinates $(x, y)$ and store, within each map cell, a single numerical value $z$ representing the height (or maximum height) of the surface or obstacle.

- **When it works well:** This representation is extremely convenient when describing a continuous surface, such as a mountain or an uphill road. In these cases, each coordinate pair $(x, y)$ corresponds to a single surface point, uniquely identified by its $z$ value.

#### The Limitations of 2.5D Maps

> **Key Concept:** Despite their significant memory savings, 2.5D maps have serious structural limitations as soon as the environment contains true 3D objects or overlapping structures.

In particular, four main problems arise:

1. **Ambiguity with complex 3D objects (e.g., a tree):** If we observe a tree from the side, the same horizontal coordinate $(x, y)$ corresponds to many points belonging to the object (the ground, low branches, the canopy above). The 2.5D map forces us to choose a single height value $z$ to store: which point should we associate with the cell, the first or the last?
2. **Inability to represent vertical objects:** For the same reason, a purely vertical object (such as a wall or trunk) has a continuum of points along the $z$ axis at the same coordinate $(x, y)$, but the map can represent only one level.
3. **The bridge and underpass problem:** Imagine a robot moving along a road and encountering a bridge. Because the highest elevation seen from above (the upper side or roadway of the bridge) is stored for position $(x, y)$, the map completely loses the information that there is empty space *under* the bridge through which the robot could pass freely.
4. **Probabilistic and navigation limitations:**
   - **No distinction between free and unknown space:** As with covered passages, we cannot distinguish between **Free Space** and **Unknown Space** below the stored surface.
   - **Nonprobabilistic map:** The number stored in each cell is simply a height $z$, not an occupancy probability. A probabilistic map therefore cannot be built directly with this basic formulation.

---

### Extended Elevation Maps

To overcome the limitation of a single level per cell, a more advanced representation called an **Extended Elevation Map** can be adopted.

The idea is to extend the normal elevation map by introducing **quantization along the vertical direction** (in addition to horizontal grid quantization in the $(x, y)$ plane), assigning occupancy or nonoccupancy information to each vertical element.

In this way, instead of saving just one number, cells can be classified and annotated (for example, using different color codes) according to their vertical configuration:
- **Surfaces viewed from above:** cells with nothing above them.
- **Presence of a *Vertical Gap*:** situations in which, at the same coordinate $(x, y)$, occupied elements are found at elevation zero (the ground), followed by free space and then occupied elements again at a higher elevation (e.g., a bridge or ceiling).
- **Vertical objects:** cells with continuous occupancy at every elevation $z$ along their height (for example a wall or column).

---

### Multi-Level Surface Maps (MLS)

The next, richer and more complex step is **Multi-Level Surface Maps (MLS)** (sometimes referred to in the transcript as an *MLS map*).

The principle is similar to that of an extended elevation map, but with finer resolution and the ability to handle multiple overlapping levels in a structured way for each $(x, y)$ cell.

#### Practical Applications and Comparison with Domestic Robots
This type of representation is fundamental for autonomous navigation by vehicles and mobile robots operating in complex environments, such as **Autonomous Cars**. In these scenarios, handling simple bridges and underpasses is insufficient; complex structures such as **multi-floor garages** must be mapped.

To understand the practical difference, comparison with an ordinary **vacuum cleaner robot** is useful:
- A domestic vacuum cleaner almost always assumes it is operating on a single flat floor, mapping only the coordinates $(x, y)$.
- Even newer models capable of managing several floors of a house do not merge the floors into a single three-dimensional structure: they simply create separate 2D maps (as though the owner had several different houses). At most, the robot can recognize which floor it is on by observing the environment, but it does not build any spatial connection between floors — and it must be moved manually, also because it has no legs for climbing stairs.
- An autonomous car, conversely, continually changes elevation (negotiating uphill and downhill slopes and ramps), and its navigation system must know precisely, within one coherent map, whether it is on the ground floor or the fourth floor of a building.

#### Information Stored in an MLS Cell
Through quantization along the vertical axis, each cell (and each level or *patch* within that cell) of an MLS map stores a set of metric and statistical parameters, including:
- The surface's **mean height** ($\mu_z$) in that cell.
- The **height variance** ($\sigma_z^2$) in that cell, representing the spread or irregularity of the points.
- The **depth / thickness value** associated with that level or surface portion.

---

### Evolutionary Summary of Metric Elevation Representations

The transition from 2.5D maps to MLS maps shows how three-dimensional expressiveness can be gained without incurring the memory cost of a full 3D grid:

```mermaid
flowchart LR
    A["2.5D Map / Elevation Map: single z value for each (x, y)"] --> B["Extended Elevation Map: vertical quantization and gap handling"]
    B --> C["MLS Map: multiple levels per cell with mean, variance and depth"]

    accTitle: Evolution of Elevation Maps
    accDescr: Diagram showing the transition from 2.5D maps through extended elevation maps to multi-level surface maps
    style A fill:#f3f4f6,stroke:#4b5563,stroke-width:2px
    style B fill:#e0f2fe,stroke:#0284c7,stroke-width:2px
    style C fill:#dcfce7,stroke:#16a34a,stroke-width:2px
```

| Representation | What It Stores per $(x, y)$ Cell | Handling Bridges / Multiple Floors | Vertical Objects |
| :--- | :--- | :--- | :--- |
| **2.5D Map (Elevation Map)** | A single height value $z$ | No (loses the free space underneath) | No (height ambiguity) |
| **Extended Elevation Map** | Vertical quantization with occupancy state | Yes (detects *vertical gaps*) | Yes (continuous occupied cells) |
| **Multi-Level Surface Map (MLS)** | Multiple levels, each with mean height, variance and depth | Yes (suitable for multi-floor garages and ramps) | Yes (high-resolution multilevel representation) |

---

### Lecture Summary: Metric Maps and Simplifying the Environment

This concluding part of the lecture summarizes the transition from complex three-dimensional representations to practical management of robotic navigation through **Metric Maps**.

#### Occupancy Grid Maps (*Occupancy Grid Maps*)
We have examined how to represent a robot's operating environment through grids. There are two main approaches to grid structure:

*   **Adaptive Grid Maps**: Divide space with variable resolution (for example through a *Quadtree*), making cells denser only near obstacles.
*   **Regular Grid Maps**: Discretize space into cells of uniform, constant size.

> **[Key Concept]**
> Although adaptive grids are theoretically more efficient at reducing memory usage, modern practice almost always favors **regular grids**.
> Hardware memory constraints are no longer as strict as in the past: the computational simplicity and ease of managing a fixed-spacing grid amply compensate for the additional memory consumption compared with a dynamic or adaptive representation.

#### The Obstacle Expansion Technique (*Grown Obstacles*)
Continuously calculating the intersection between the robot's real geometric shape (with its kinematics and footprint) and the shape of obstacles during **Path Planning** is computationally expensive.

To simplify the problem in **Configuration Space** (*C-Space*):
1. The robot's representation is reduced to a single **geometric point** $P = (x, y)$.
2. Obstacles in the map are geometrically expanded by an amount equal to the robot's footprint radius $r_{robot}$.

```mermaid
flowchart LR
    subgraph Spazio Reale
        A["Extended Robot (Radius r)"] --> C["Robot / Obstacle Geometry Intersection"]
        B["Real Obstacle"] --> C
    end

    subgraph Spazio delle Configurazioni (C-Space)
        D["Point Robot (r = 0)"] --> F["Point-in-Polygon Collision Check"]
        E["Expanded Obstacle (+ r)"] --> F
    end

    C -->|"Computational Simplification"| F

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style B fill:#ffe0b2,stroke:#f57c00,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#ffcdd2,stroke:#d32f2f,stroke-width:2px
```

Mathematically, if the obstacle is defined by the set of points $O \subset \mathbb{R}^2$ and the robot is modeled as a disk of radius $r$, the expanded obstacle $O_{grown}$ corresponds to the Minkowski sum ($\oplus$) of the obstacle and the robot's shape:

$$O_{grown} = O \oplus B_r(0) = \{ p + q \mid p \in O, \|q\| \le r \}$$

In this way, collision checking is reduced to a simple test: determine whether the point representing the robot belongs to the set $O_{grown}$.

---

### Determinism Assumptions and Handling Noise in the Real World

Most classical planning algorithms (such as $A^*$, Dijkstra or visibility graphs) operate under the assumption of a **deterministic**, perfectly known environment.

#### Theoretical Algorithms vs. Operational Reality

> **[Key Concept]**
> Theoretical planning algorithms assume that:
> 1. The map is perfectly accurate and free of uncertainty.
> 2. The robot's control actions are completely deterministic (that is, sending a command to move forward by $1\text{ m}$ moves the robot by exactly $1\text{ m}$).
>
> In physical reality, both perception of the environment (through sensors) and actuation (through motors) are affected by **noise** and stochastic uncertainty.

When a theoretical plan is applied on a real platform, the robot must continually integrate real-time compensation mechanisms (such as state estimation filters and local/reactive planning) to correct deviations caused by odometry noise and dynamic obstacles not anticipated in the initial metric map.

---

### Looking Ahead to the Next Lecture: From Metric to Topological Maps

In upcoming lectures, the focus will shift from purely geometric representations to ones with a higher level of abstraction:

*   **Metric Maps**: Precise definition of object coordinates $(x, y, z)$ and distances in space. Useful for low-level control and obstacle avoidance.
*   **Topological Maps**: Representation of the environment through graphs, in which **nodes** represent places of interest or significant states (e.g., "Corridor", "Laboratory", "Room A"), and **edges** represent connectivity or the actions needed to move between them.

Reasoning at the topological level allows large-scale paths to be planned without processing the enormous amount of geometric data characteristic of grid maps.

---

### Motion Planning in $C$-Space and the Limits of Geometric Perfection

#### Point Representation in Configuration Space

In the classical formulation of **Motion Planning**, the robot's complex geometry is simplified by reducing the system to a **single point** moving within a **Configuration Space** (or $C$-space) of $n$ dimensions.

For example, consider a robot operating in 3D configuration space (defined by position and orientation parameters, such as $x$, $y$ and $\theta$). Its behavior can be analyzed by projecting the system along one of the dimensions. By taking a section of 3D space along the $y$ axis, the robot's instantaneous position is represented simply as a point with coordinates $(\theta, x)$ within a 2D plane.

```mermaid
flowchart TD
    accTitle: Comparison between Ideal Model and Physical Reality
    accDescr: Diagram comparing the deterministic motion planning assumption with the limits of real-world perception.

    subgraph Ideale ["Traditional Motion Planning Assumption"]
        A["Robot = Single Point in C-Space $(\theta, x)$"] --> B["Perfect and Deterministic Environment Geometry"]
        B --> C["Calculated Trajectory"]
    end

    subgraph Reale ["Operational Reality (Real World)"]
        D["Perception Noise"] --> E["Irregular Surfaces and Obstacles"]
        E --> F["Apparently Fluctuating Object Positions"]
    end

    C <-->|"Deviation/Discrepancy"| F

    style Ideale fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style Reale fill:#ffebee,stroke:#d32f2f,stroke-width:2px
```

#### The Ideal Limit of Deterministic Models

> **Key Concept**: Most traditional *motion planning* algorithms assume **perfect, deterministic geometric knowledge of the environment** (*perfect geometric knowledge*). In operational reality, this assumption breaks down because of sensor uncertainty.

The main issues associated with this simplification lie in the discrepancy between the mathematical model and the real world:

* **Nonideal Geometries**: Real obstacles never correspond exactly to perfect geometric primitives. For example, a cylindrical pillar will never be a perfect circle in the workspace.
* **Surface Irregularities**: Real surfaces are never perfectly smooth or regular as described by CAD models.
* **Uncertainty and *Perception Noise***: Because of the intrinsic noise of sensors (cameras, LiDAR, depth sensors), object perception is not static. Although physically stationary, obstacles exhibit small, continuous fluctuations in the perceived map, appearing to be "constantly moving".

In conclusion, theoretical path planning provides an optimal solution in the domain of ideal geometric configurations, but must be integrated with robust control systems or uncertainty-tracking algorithms to operate effectively in real environments.
