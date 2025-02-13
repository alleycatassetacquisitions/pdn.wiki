# **Overview***

The Portable Data Node (PDN) project operates through a structured, modular architecture centered on a state machine. This state-driven design allows the system to perform distinct operations and manage transitions smoothly, ensuring efficient use of hardware resources and consistent control flow.

# **State Machine Concept**

At the core of PDN’s functionality is the state machine, which serves as the control structure for managing system behavior. Each system state encapsulates a specific phase of operation, with lifecycle methods governing initialization, active processing, and clean-up. These lifecycle methods—`onStateMounted`, `onStateLoop`, and `onStateDismounted`—are standardized across states, allowing each to define unique interactions with hardware components like LEDs, buttons, and displays.

## State Lifecycle Methods

1. **onStateMounted**: Initializes the state-specific settings and prepares hardware resources. Called once when the state becomes active.
    
2. **onStateLoop**: Manages the ongoing tasks while the state is active. This method runs continuously in a loop, checking for inputs or other conditions that may trigger transitions to other states.
    
3. **onStateDismounted**: Performs any necessary cleanup operations before exiting the state. This may include resetting hardware or clearing temporary data.
    

Each state’s lifecycle methods are designed to interact with the PDN’s hardware by using the Device Class, abstracting hardware-specific details to simplify and standardize state-specific logic. The state machine also supports **state transitions**, which define the conditions and rules that move the system from one state to another, ensuring each operation progresses according to predefined logic and system goals.

**PDN Architecture Diagram** 

```mermaid
flowchart TD

    A["Portable Data Node"] --> B["State Machine"]

    A --> C["Device Class"]

  

    %% State Machine

    B --> B1["State"]

    B --> B2["Implementations"]

  

    %% State

    B1 --> B1_1[" Lifecycle"]

    B1_1 --> B1_1a["onStateMounted(Device* PDN)"]

    B1_1a --> |"Invoked Exactly Once When State becomes current."| B1_1b["Example use case - Set new image to screen."]

    B1_1 --> B1_2["onStateLoop(Device* PDN)"]

    B1_2 --> |"Invoked N times, until state transition is validated"| B1_2a["Animate the LED's"]

    B1_1 --> B1_3["onStateDismounted(Device* PDN)"]

    B1_3 --> |"Invoked Exactly Once, after a state transition"| B1_3a["Reset LED's, clear Serial buffer"]

  

    B1 --> B1_4["StateTransition"]

    B1_4 --> |"Conditions/rules for transitioning out of current state"| B1_4a["A Pointer to the State to transition to."]

    B1 --> B1_5["State Dependent Serial Communication"]

    B1_5 --> |"State's can register valid messages to receive/send over serial"| B1_5a["Listen for them"]

  

    %% Implementations

    B2 --> B2_1["OperatingSystem"]

    B2_1 --> B2_1a["Quickdraw"]

    B2_1a --> |"Quickdraw::Handshake"| B2_1aa["Handles the Quickdraw Handshake State logic"]

    B2_1 --> B2_2["ExternalAPI State Machine"]

    B2_2 --> B2_2a["Transmit Points off device"]

    B2_2 --> B2_2b["Initialize device with new player"]

    B2_2 --> B2_2c["Other external API's"]

    B2_1 --> B2_3["Live QA State Machine"]

  

    %% Device Class

    C --> C1["Hide the concrete impl of device peripherals"]

    C1 --> C1_1["Pattern"]

    C1_1 --> C1_1a["Abstract Interface"]

    C1_1a --> |"pdn-libs/"| C1_1aa["<peripheral>.hpp"]

    C1_1 --> C1_1b["Concrete Implementation"]

    C1_1b --> |"include/"| C1_1ba["pdn-<peripheral>.hpp"]

    C1_1b --> |"src/"| C1_1bb["pdn-<peripheral>.cpp"]

  

    %% Device Libraries

    C --> C2["Display"]

    C2 --> |"U8g2 library"| C2a[" "]

    C --> C3["Buttons"]

    C3 --> |"OneButton library"| C3a[" "]

    C --> C4["Vibration"]

    C4 --> |"No libs"| C4a[" "]

    C --> C5["Serial"]

    C5 --> |"HardwareSerial (Arduino core)"| C5a[" "]

    C --> C6["Wireless"]

    C6 --> |"ESP-NOW library"| C6a[" "]

    C --> C7["LED's"]

    C7 --> |"FastLED library"| C7a[" "]
```