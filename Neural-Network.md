# Neural Network  

<img src="https://github.com/MZaFaRM/PetriPixel/blob/main/assets/images/docs/neural.png">  

The **Neural Network** in PetriPixel determines how creatures process sensory input and choose actions. Each sensor and its connections function as a **forest of trees**, where each tree independently processes inputs.  

> The actuators with values equal to the highest activation in a tree are selected, and their corresponding actions are performed.  

---

## Forward Propagation Algorithm  
Below is a simplified algorithm for **processing sensory input** and selecting actions:  

1. **Initialize sensors** with input values.  
2. **Set bias nodes** to `1`.  
3. **Identify tree roots** (nodes without incoming connections).  
4. **Group connections** into separate trees.  
5. **Propagate activations** from roots to connected nodes using weights.  
6. **Apply activation function** to non-sensor nodes.  
7. **Find highest activation** for each tree’s output.  
8. **Select actuators** corresponding to those highest values.  

> **Multiple actions can be performed at once** if their activators have the same highest value.  

---

# Sensors & Actuators  

## Sensors (Inputs)  
Sensors provide environmental data to the neural network, influencing decision-making. If a sensor is marked **(if visible)**, the relevant sensor **must be selected first**, as it stores context for actuator calculations.  

### Random & Environmental Sensors  
| **Code** | **Description** | **Output Range** |
|---------|---------------|----------------|
| **RNs** | Random noise generator | `-1` (Low) → `1` (High) |
| **FDi** | Distance to nearest **plant shrub** | `-1` (On it) → `1` (Farthest) |
| **FAm** | Density of **plant shrubs** nearby | `-1` (None) → `1` (More than 10) |

### Creature Detection Sensors  
| **Code** | **Description** | **Output Range** |
|---------|---------------|----------------|
| **ADi** | Distance to nearest **same-species critter** | `-1` (On it) → `1` (Farthest) |
| **ODi** | Distance to nearest **other-species critter** | `-1` (On it) → `1` (Farthest) |
| **CDi** | Distance to nearest **any-species critter** | `-1` (On it) → `1` (Farthest) |
| **AAm** | Density of **same-species critters** nearby | `-1` (None) → `1` (More than 10) |
| **OAm** | Density of **other-species critters** nearby | `-1` (None) → `1` (More than 10) |
| **CAm** | Density of **any-species critters** nearby | `-1` (None) → `1` (More than 10) |

### Interaction & Context Sensors  
| **Code** | **Description** | **Output Range** |
|---------|---------------|----------------|
| **MsD** | Distance to **mouse pointer** (if visible) | `-1` (On it) → `1` (Farthest) |
| **MSa** | Whether **mating signal** was accepted | `-1` (No) → `1` (Yes) |

### Self-State Sensors  
| **Code** | **Description** | **Output Range** |
|---------|---------------|----------------|
| **CEn** | Current **energy level** | `-1` (Empty) → `1` (Full) |
| **CAg** | Current **age** | `-1` (Newborn) → `1` (Old) |
| **CFi** | Current **fitness** vs average | `-1` (Low) → `1` (High) |
| **RSt** | **Reproduction state** | `-1` (Not ready) → `0` (Ready) → `1` (Mating) |
| **DSt** | **Defense state** | `-1` (Not activated) → `1` (Activated) |

---

## Actuators (Outputs)  
Actuators determine how the critter responds to its environment.  

> Some actuators depend on pre-selected sensors to function. The sensor must first store the relevant data (e.g., detecting food, locating the mouse pointer, or spotting other creatures). If the appropriate sensor is not selected, these actuators will not work properly. This is what **IF VISIBLE** means.

### Movement Actions  
| **Code** | **Action** |
|---------|------------|
| **Mv**  | Move in a **random direction** |
| **MvS** | Move towards **same-species critter** (if visible) |
| **MvO** | Move towards **other-species critter** (if visible) |
| **MvA** | Move towards **any-species critter** (if visible) |
| **MvF** | Move towards **nearest food source** (if visible) |
| **MvM** | Move towards **mouse pointer** (if visible) |

### Defensive Actions  
| **Code** | **Action** |
|---------|------------|
| **ADe** | **Activate** defense mechanism |
| **DDe** | **Deactivate** defense mechanism |

### Avoidance Actions  
| **Code** | **Action** |
|---------|------------|
| **AvS** | Move **away** from **same-species critter** (if visible) |
| **AvO** | Move **away** from **other-species critter** (if visible) |
| **AvA** | Move **away** from **any-species critter** (if visible) |
| **AvF** | Move **away** from **nearest food source** (if visible) |
| **AvM** | Move **away** from **mouse pointer** (if visible) |

### Other Actions  
| **Code** | **Action** |
|---------|------------|
| **Eat** | **Consume** food if available |
| **SMS** | **Send a mating signal** to a nearby **same-species critter** (if visible) |
| **Mte** | **Attempt to mate** if a potential mate is found |

---

## Example Neural Networks  

### Example 1: Basic Food Detection
**Description**:  
If food is nearby, the creature eats food; otherwise, it wanders.  

**Weights**:  
| **Sensor** | **Weight** | **Actuator** |
|------------|------------|--------------|
| **FDi**    | 1          | **Mv**       |
| **FDi**    | -1         | **Eat**      |

<img src="https://github.com/MZaFaRM/PetriPixel/blob/main/assets/images/docs/example-1.png">

---

### Example 2: Interactive Feeding
**Description**:  
If the mouse pointer is near, the creature moves towards it; if food is nearby, the creature eats the food.  

**Weights**:  
| **Sensor** | **Weight** | **Actuator** |
|------------|------------|--------------|
| **MsD**    | -1         | **MvM**      |
| **FDi**    | -1         | **Eat**      |

<img src="https://github.com/MZaFaRM/PetriPixel/blob/main/assets/images/docs/example-2.png">

---

### Example 3: Hostile interaction  
**Description**:  
If an organism of another species is nearby, the creature moves towards it and activates its defense mechanism. This behavior is designed for entities like `Swordlings` to attack other organisms. If no other species is near, it will wander and deactivate its defense mechanism.  

**Weights**:  
| **Sensor** | **Weight** | **Actuator** |
|------------|------------|--------------|
| **ODi**    | -1         | **MvO**      |
| **ODi**    | -1         | **ADe**      |
| **ODi**    | 1          | **DDe**      |
| **ODi**    | 1          | **Mv**       |

<img src="https://github.com/MZaFaRM/PetriPixel/blob/main/assets/images/docs/example-3.png">


