# **State Machine Implementations Overview**

`State-machine.hpp` contains the foundational implementation of the `StateMachine` class, which serves as a base class for various state machines in the PDN project. This base `StateMachine` class manages states and transitions in a generic, reusable manner, which other specific state machines (like `Quickdraw` and `HandshakeStateMachine`) build upon.

**Overview of `StateMachine` in `state-machine.hpp`**

*   **Purpose**: The `StateMachine` class in `lib/pdn-libs/state-machine.hpp` provides the core structure for handling state transitions, including lifecycle management of states (`onStateMounted`, `onStateLoop`, `onStateDismounted`). It is not tied to any specific application or set of states but is instead designed as a flexible foundation that can be extended to handle different operational contexts.
    
*   **Key Components**:
    
    *   **State Mapping and Transitions**: The `stateMap` holds the states, and transition checks are managed via methods like `checkStateTransitions`.
        
    *   **Lifecycle Methods**: `initialize`, `loop`, `commitState`, and `checkStateTransitions` handle the setup, execution, and transition of states.
        

The `state-machine.hpp` file is critical to ensuring a modular and scalable design, allowing the PDN to run multiple "applications" (like games or communication processes) by extending this base `StateMachine` class with specific logic and transitions as seen in files like `quickdraw.cpp` and `handshake-machine.cpp`​​​.

* * *

## **State Machine Implementation: Quickdraw**

### Quickdraw State Machine

The `Quickdraw` state machine manages the primary gameplay loop for the Quickdraw game on the Portable Data Node (PDN). It controls the flow of the game from initialization, player input handling, handshake synchronization, and the duel sequence, through to the game’s win/lose outcome. By extending the base `StateMachine` class, `Quickdraw` coordinates a series of game states and transitions, handling the full lifecycle of a Quickdraw game session.

**File Path**: `src/game/quickdraw.cpp`

**Overview**

The `Quickdraw` class extends the `StateMachine` and is responsible for executing the main gameplay loop of the Quickdraw game. It sets up a series of states representing different phases of the game, such as idle, handshake, countdown, duel, and outcome states (win/lose). This state machine ensures the game progresses in a controlled sequence, responding to player actions and game events.

#### Key States

1.  **Sleep**
    
    *   **Purpose**: Represents the dormant state of the game, waiting for activation.
        
    *   **Transition**: Moves to `AwakenSequence` when the player initiates the game.
        
2.  **AwakenSequence**
    
    *   **Purpose**: Handles the activation process, preparing the game for the idle state.
        
    *   **Transition**: Advances to `Idle` once the activation sequence is complete.
        
3.  **Idle**
    
    *   **Purpose**: Waits for the player to initiate the handshake phase, signaling readiness for the duel.
        
    *   **Transition**:
        
        *   Moves to `Handshake` when the player initiates a connection.
            
        *   Returns to `Sleep` if no action is taken.
            
4.  **Handshake**
    
    *   **Purpose**: Synchronizes with the opponent device, ensuring both players are ready and roles are assigned.
        
    *   **Transition**:
        
        *   Proceeds to `ConnectionSuccessful` if the handshake completes successfully.
            
        *   Returns to `Idle` if the handshake fails or is canceled.
            
5.  **ConnectionSuccessful**
    
    *   **Purpose**: Notifies the player that the connection and handshake were successful.
        
    *   **Transition**: Advances to `DuelCountdown` to begin the countdown sequence.
        
6.  **DuelCountdown**
    
    *   **Purpose**: Initiates the countdown before the duel begins, building anticipation for the players.
        
    *   **Transition**: Moves to `Duel` after the countdown completes.
        
7.  **Duel**
    
    *   **Purpose**: Represents the main gameplay phase where players engage in the Quickdraw duel.
        
    *   **Transition**:
        
        *   Moves to `Win` if the player successfully reacts first.
            
        *   Moves to `Lose` if the opponent reacts first.
            
        *   Returns to `Idle` if the duel is interrupted or canceled.
            
8.  **Win**
    
    *   **Purpose**: Handles the end-of-game scenario when the player wins the duel.
        
    *   **Transition**: Resets the game by transitioning back to `Sleep`.
        
9.  **Lose**
    
    *   **Purpose**: Handles the end-of-game scenario when the player loses the duel.
        
    *   **Transition**: Resets the game by transitioning back to `Sleep`.
        

#### Unique Features

1.  **Player Role Handling**
    
    *   The `Quickdraw` state machine sets the active communication port (`OUTPUT_JACK` or `INPUT_JACK`) based on the player’s role (Hunter or Bounty) using the `setActiveComms` method.
        
2.  **Sequential State Progression**
    
    *   The `populateStateMap()` method defines a linear sequence of states, ensuring the game progresses smoothly through its phases, with explicit transitions handling various game scenarios.
        
3.  **Integration with Player and Device**
    
    *   The `Quickdraw` state machine integrates closely with the `Player` and `Device` classes, using player status and device communication to control state transitions.
        

#### Key Methods

1.  **Constructor and Destructor**
    
    **Purpose**: Initializes the `Quickdraw` state machine with a pointer to the `Player` and `Device` objects. The destructor ensures proper cleanup by resetting the player pointer and clearing the matches list.
    
    **Code**:
    
    ```
    Quickdraw::Quickdraw(Player* player, Device* PDN) : StateMachine(PDN) {
        this->player = player;
        PDN->setActiveComms(player->isHunter() ? SerialIdentifier::OUTPUT_JACK : SerialIdentifier::INPUT_JACK);
    }
    
    Quickdraw::~Quickdraw() {
        player = nullptr;
        matches.clear();
    }
    ```
    
2.  `populateStateMap()`
    
    **Purpose**: Defines the sequence of states and their respective transitions for the Quickdraw game.
    
    **Code**:
    
    ```
    void Quickdraw::populateStateMap() {
        Sleep* dormant = new Sleep(player, 0);
        AwakenSequence* activationSequence = new AwakenSequence();
        Idle* activated = new Idle(player);
        Handshake* handshake = new Handshake(player);
        ConnectionSuccessful* duelAlert = new ConnectionSuccessful(player);
        DuelCountdown* duelCountdown = new DuelCountdown(player);
        Duel* duel = new Duel(player);
        Win* win = new Win(player);
        Lose* lose = new Lose(player);
    
        dormant->addTransition(new StateTransition(std::bind(&Sleep::transitionToAwakenSequence, dormant), activationSequence));
        activationSequence->addTransition(new StateTransition(std::bind(&AwakenSequence::transitionToIdle, activationSequence), activated));
        activated->addTransition(new StateTransition(std::bind(&Idle::transitionToHandshake, activated), handshake));
        handshake->addTransition(new StateTransition(std::bind(&Handshake::transitionToConnectionSuccessful, handshake), duelAlert));
        handshake->addTransition(new StateTransition(std::bind(&Handshake::transitionToIdle, handshake), activated));
        duelAlert->addTransition(new StateTransition(std::bind(&ConnectionSuccessful::transitionToCountdown, duelAlert), duelCountdown));
        duelCountdown->addTransition(new StateTransition(std::bind(&DuelCountdown::shallWeBattle, duelCountdown), duel));
        duel->addTransition(new StateTransition(std::bind(&Duel::transitionToActivated, duel), activated));
        duel->addTransition(new StateTransition(std::bind(&Duel::transitionToWin, duel), win));
        duel->addTransition(new StateTransition(std::bind(&Duel::transitionToLose, duel), lose));
        win->addTransition(new StateTransition(std::bind(&Win::resetGame, win), dormant));
        lose->addTransition(new StateTransition(std::bind(&Lose::resetGame, lose), dormant));
    
        stateMap.push_back(dormant);
        stateMap.push_back(activationSequence);
        stateMap.push_back(activated);
        stateMap.push_back(handshake);
        stateMap.push_back(duelAlert);
        stateMap.push_back(duelCountdown);
        stateMap.push_back(duel);
        stateMap.push_back(win);
        stateMap.push_back(lose);
    }
    ```
    
3.  `getImageForAllegiance()`
    
    **Purpose**: Retrieves the appropriate image for the player's allegiance and specified image type.
    
    **Code**:
    
    ```
    Image Quickdraw::getImageForAllegiance(Allegiance allegiance, ImageType whichImage) {
        return getCollectionForAllegiance(allegiance)->at(whichImage);
    }
    ```
    

* * *

### **State Machine Implementation: HandshakeStateMachine**

The `HandshakeStateMachine` manages the initialization and role synchronization process between Portable Data Node (PDN) devices. It ensures that both devices are properly connected, roles are assigned (Hunter or Bounty), and the handshake process is completed successfully before transitioning into the gameplay phase.

**File Path**: `src/game/handshake-machine.cpp`

#### Overview

The `HandshakeStateMachine` class extends the base `StateMachine` and coordinates the handshake process through a series of predefined states. It handles serial communication between PDN devices to exchange roles, match confirmation, and final acknowledgment. The handshake sequence ensures that both devices are synchronized and ready to enter gameplay.

#### Key States

1.  **HandshakeInitiateState**
    
    *   **Purpose**: Begins the handshake process by sending an initial connection request.
        
    *   **Transition**: Moves to `HandshakeReceiveBattleState` when the connection request is acknowledged.
        
2.  **HandshakeReceiveBattleState**
    
    *   **Purpose**: Waits for and receives match confirmation from the connected device.
        
    *   **Transition**: Advances to `HandshakeSendRoleState` once the match confirmation is received.
        
3.  **HandshakeSendRoleState**
    
    *   **Purpose**: Sends the player's role (Hunter or Bounty) to the opponent device.
        
    *   **Transition**: Proceeds to `HandshakeReceiveRoleState` after successfully transmitting the role.
        
4.  **HandshakeReceiveRoleState**
    
    *   **Purpose**: Receives the assigned role from the opponent device via serial communication.
        
    *   **Transition**: Moves to `HandshakeFinalAckState` upon successful role reception.
        
5.  **HandshakeFinalAckState**
    
    *   **Purpose**: Confirms the completion of the handshake by exchanging final acknowledgment messages.
        
    *   **Transition**: Advances to `HandshakeTerminalState` once the handshake is confirmed as successful.
        
6.  **HandshakeTerminalState**
    
    *   **Purpose**: Marks the end of the handshake process, transitioning control to the next phase (idle or gameplay).
        
    *   **Transition**: This is the final state, indicating the handshake sequence is complete.
        

#### Unique Features

1.  **Serial Communication for Role Synchronization**
    
    *   The `HandshakeStateMachine` relies heavily on serial communication to exchange match details and role information. It uses the methods defined in the `DeviceSerial` class to send and receive data between connected PDN devices.
        
2.  **Sequential State Transitions**
    
    *   The `populateStateMap()` method defines a clear, linear sequence of state transitions, ensuring the handshake progresses in a controlled and predictable manner.
        
3.  **Error Handling and Robustness**
    
    *   The state transitions use condition checks (e.g., `transitionToReceiveBattle`, `handshakeSuccessful`) to ensure that each phase of the handshake completes successfully before moving to the next. This design helps handle potential communication errors or retries if the expected data is not received.
        

#### Key Methods

1.  **Constructor and Destructor**
    
    **Purpose**: Initializes the `HandshakeStateMachine` with a pointer to the `Player` and `Device` objects. The destructor resets the `player` pointer to `nullptr`.
    
    **Code**:
    
    ```
    HandshakeStateMachine::HandshakeStateMachine(Player *player, Device *PDN) : StateMachine(PDN) {
        this->player = player;
    }
    
    HandshakeStateMachine::~HandshakeStateMachine() {
        player = nullptr;
    }
    ```
    
2.  `populateStateMap()`
    
    **Purpose**: Defines the sequence of states and their respective transitions for the handshake process.
    
    **Code**:
    
    ```
    void HandshakeStateMachine::populateStateMap() {
        HandshakeInitiateState *initiateState = new HandshakeInitiateState(this->player);
        HandshakeReceiveBattleState *receiveBattleState = new HandshakeReceiveBattleState(this->player);
        HandshakeSendRoleState *sendRoleState = new HandshakeSendRoleState(this->player);
        HandshakeReceiveRoleState *receiveRoleState = new HandshakeReceiveRoleState(this->player);
        HandshakeFinalAckState *finalAckState = new HandshakeFinalAckState(this->player);
        HandshakeTerminalState *terminalState = new HandshakeTerminalState();
    
        initiateState->addTransition(
            new StateTransition(
                std::bind(&HandshakeInitiateState::transitionToReceiveBattle, initiateState),
                receiveBattleState));
    
        receiveBattleState->addTransition(
            new StateTransition(
                std::bind(&HandshakeReceiveBattleState::transitionToSendRole, receiveBattleState),
                sendRoleState));
    
        sendRoleState->addTransition(
            new StateTransition(
                std::bind(&HandshakeSendRoleState::transitionToReceiveRole, sendRoleState),
                receiveRoleState));
    
        receiveRoleState->addTransition(
            new StateTransition(
                std::bind(&HandshakeReceiveRoleState::transitionToFinalAck, receiveRoleState),
                finalAckState));
    
        finalAckState->addTransition(
            new StateTransition(
                std::bind(&HandshakeFinalAckState::handshakeSuccessful, finalAckState),
                terminalState));
    
        stateMap.push_back(initiateState);
        stateMap.push_back(receiveBattleState);
        stateMap.push_back(sendRoleState);
        stateMap.push_back(receiveRoleState);
        stateMap.push_back(finalAckState);
        stateMap.push_back(terminalState);
    }
    ```
    
3.  `handshakeSuccessful()`
    
    **Purpose**: Checks if the handshake process was completed successfully by verifying if the current state is `HandshakeTerminalState`.
    
    **Code**:
    
    ```
    bool HandshakeStateMachine::handshakeSuccessful() {
        return getCurrentState()->getStateId() == HANDSHAKE_TERMINAL_STATE;
    }
    ```
    

* * *

