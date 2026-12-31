# Engineering Exploration: Floor-Mopping Robot

Design files for a small floor-mopping robot. The repository walks through the engineering design process from requirements to a final model: a functional specification, functional clustering, a morphological chart of design options, interface and performance specifications, hand-drawn concept sketches, bills of materials, circuit diagrams, Simulink/Stateflow control models, and Autodesk Inventor 3D parts.

The robot is built around an Arduino Mega. It drives on four 30 rpm DC gear motors through L298N-style motor driver boards. A water pump sprays water and antiseptic onto the floor, two IR sensors detect obstacles, a buzzer and LEDs alert the user, and a Bluetooth module provides remote control.

![Final model](Final%20Model.PNG)

## Contents

- **Requirements and specifications:** functional specification, functional clustering, and interface and performance specifications
- **Concept generation:** a morphological chart and four hand-drawn design concepts
- **Bills of materials:** the full BOM and separate BOMs for the casing, mopping and user-interface subsystems
- **Electronics:** circuit diagrams for each subsystem and for the final combined circuit
- **Control logic:** Simulink/Stateflow models for movement, the pump and the user interface
- **CAD:** Autodesk Inventor part files (`.ipt`) and an archive with the full assembly

## Functional specification

| Function | Specification |
| --- | --- |
| Alert the user | Buzz for 1 s when an obstacle is detected |
| Sense obstacles | Detect an obstacle at least 10 cm away |
| Work time | Run for at least 1 hour |
| Spray water | Spray water onto the floor below the robot |
| Store water | Hold at least 200 ml of water and antiseptic |
| Customizable | The casing design can be changed to suit the customer |

![Functional specification](Functional%20specification.PNG)

### Functional decomposition

| Functional | Functional clustering |
| --- | --- |
| ![Functional](Functional.PNG) | ![Functional clustering](Functional%20Clustering.PNG) |

### Interface and performance specifications

![Interface performance specification 0](Interface%20Perfomance%20Specification%280%29.PNG)
![Interface performance specification 1](Interface%20Perfomance%20Specification%281%29.PNG)
![Interface performance specification 2](Interface%20Perfomance%20Specification%282%29.PNG)

## Concept generation

The morphological chart compares options for each function, such as the drive type, obstacle sensor, alert method, user interface, mop type, water movement, water storage and water dispensing.

<img src="Morphological%20Chart.PNG" alt="Morphological chart" width="420">

### Design sketches

| Design 1 | Design 1.1 |
| --- | --- |
| <img src="Design%201.JPG" alt="Design 1" width="400"> | <img src="Design%201.1.JPG" alt="Design 1.1" width="400"> |
| **Design 2** | **Design 3** |
| <img src="Design%202.JPG" alt="Design 2" width="400"> | <img src="Design%203.JPG" alt="Design 3" width="400"> |
| **Design 4** | |
| <img src="Design%204.JPG" alt="Design 4" width="400"> | |

## Bill of materials

The full bill of materials covers all three subsystems: casing, mopping and user interface.

![Bill of materials (full)](Bill%20of%20materials%20%28full%29.PNG)

| Subsystem | BOM |
| --- | --- |
| Casing | ![Bill of material (Casing)](Bill%20of%20material%28Casing%29.PNG) |
| Mopping | ![Bill of materials (Mopping)](Bill%20of%20materials%20%28Mopping%29.PNG) |
| User interface | ![Bill of materials (User Interface)](Bill%20of%20materials%20%28User%20Interface%29.PNG) |

## Circuit diagrams

### Final circuit

![Final circuit diagram](Final%20Circuit%20Diagram.PNG)

### Subsystem circuits

| Mopping | Casing | User interface |
| --- | --- | --- |
| ![Mopping circuit diagram](Moping%20Circuit%20Diagram.PNG) | ![Casing circuit diagram](Casing%20Circuit%20Diagram.PNG) | ![User interface circuit diagram](Usre%20Interfase%20Circuit%20Diagram.PNG) |

## Control logic (Simulink / Stateflow)

The Stateflow chart has two top-level states, `Pump_off` and `Pump_on`. Each state contains the movement states `Front`, `Turn_left`, `Turn1_right`, `Turn_Back` and `Stop`. Transitions depend on the Bluetooth command (`blu`) and the two IR sensor inputs (`ir1`, `ir2`). Each state sets the left and right motor outputs (`Lm1`, `Lm2`, `Rm1`, `Rm2`), the buzzer (`Buz`) and the pump (`Pum`).

![Simulink chart](Simulink_chart.PNG)

| Full model | Movement | Movement chart |
| --- | --- | --- |
| ![Simulink full](Simulink_Full.PNG) | ![Simulink movement](Simulink_movement.PNG) | ![Simulink movement chart](Simulink_chart_movemrnt.PNG) |
| **Pump chart** | **User input** | |
| ![Simulink pump chart](Simulink_chart_pump.PNG) | ![Simulink user](Simulink_user.PNG) | |

## 3D models

| Model | Model 2 | Cover |
| --- | --- | --- |
| ![Model](Model.PNG) | ![Model 2](Model%202.PNG) | ![Cover](Cover.PNG) |

The parts were modelled in Autodesk Inventor:

- `trail *.ipt` and `dc clamps.ipt` are individual part files.
- `3D Models.zip` is a **RAR archive**, despite its `.zip` extension. It contains the same part files plus the assemblies `Assembly2.iam` and `Assembly3.iam`. Open it with `unrar`, 7-Zip or WinRAR.

## Tech stack

- Arduino Mega, L298N-style motor drivers, DC gear motors, water pump, IR sensors, buzzer, LEDs and a Bluetooth module
- MATLAB Simulink / Stateflow for the control logic
- Autodesk Inventor for the 3D parts and assemblies

## How to view

1. Clone the repository:
   ```sh
   git clone https://github.com/Joel-Dandin/Engineering-Exploration.git
   ```
2. Open the `.PNG` and `.JPG` files in any image viewer.
3. Extract the CAD archive and open the `.iam` assemblies or `.ipt` parts in Autodesk Inventor:
   ```sh
   unrar x "3D Models.zip"
   ```

## Project structure

```
.
├── Functional specification.PNG, Functional.PNG, Functional Clustering.PNG
├── Interface Perfomance Specification(0|1|2).PNG
├── Morphological Chart.PNG
├── Design 1.JPG, Design 1.1.JPG, Design 2.JPG, Design 3.JPG, Design 4.JPG
├── Bill of materials (full).PNG
├── Bill of material(Casing).PNG, Bill of materials (Mopping).PNG, Bill of materials (User Interface).PNG
├── Final Circuit Diagram.PNG
├── Casing Circuit Diagram.PNG, Moping Circuit Diagram.PNG, Usre Interfase Circuit Diagram.PNG
├── Simulink_Full.PNG, Simulink_chart*.PNG, Simulink_movement.PNG, Simulink_user.PNG
├── Model.PNG, Model 2.PNG, Final Model.PNG, Cover.PNG
├── trail *.ipt, dc clamps.ipt   # Autodesk Inventor parts
├── 3D Models.zip                # RAR archive with parts and assemblies
└── license
```

## License

Released under the GNU General Public License v3.0. See [license](license).
