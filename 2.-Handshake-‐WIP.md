## **Handshake States in Quickdraw**

Summary of Handshake States in Quickdraw

The handshake process in the Quickdraw game is managed through a series of sequential states defined in `handshake-states.hpp` and implemented in related files. The primary handshake states include:

1.  **Initiate**: Begins the handshake process by sending an initial connection request to the opponent device.
    
2.  **ReceiveBattle**: Waits for and receives confirmation of the match from the connected device.
    
3.  **ReceiveRole**: Retrieves the assigned role (Hunter or Bounty) for the player via serial communication.
    
4.  **SendRole**: Sends the current player’s role information to the opponent device.
    
5.  **FinalAck**: Confirms the completion of the handshake by exchanging final acknowledgment messages between devices.
    
6.  **Terminal**: Marks the end of the handshake process, transitioning control to the main game loop or idle state.
    

* * *

## Handshake States

### **1\. State: HandshakeInitiateState**

**File Location**: `src/game/quickdraw-states/handshake-states/initiate-state.cpp`

#### **Lifecycle Methods**

#### **1\.** `onStateMounted(Device *PDN)`

*   **Purpose**: Prepares the handshake initiation by sending the appropriate battle message based on the player's role (Hunter or Bounty).
    
*   **Code**:
    
    ```
    void HandshakeInitiateState::onStateMounted(Device *PDN) {
        for (int i = 0; i < responseStringMessages.size(); i++) {
            PDN->writeString(&responseStringMessages[i]);
        }
        transitionToReceiveBattleState = true;
    }
    ```
    

#### **2\.** `onStateDismounted(Device *PDN)`

*   **Purpose**: Resets the transition flag before exiting the HandshakeInitiateState.
    
*   **Code**:
    
    ```
    void HandshakeInitiateState::onStateDismounted(Device *PDN) {
        transitionToReceiveBattleState = false;
    }
    ```
    

#### ***Transitions***

*   **Transition to ReceiveBattleState**:
    
    *   The state transitions to `ReceiveBattleState` when the handshake initiation is successful, indicated by the `transitionToReceiveBattleState` flag.
        
*   **Transition Code**::
    

```
bool HandshakeInitiateState::transitionToReceiveBattle() {
    return transitionToReceiveBattleState;
}
```

* * *

### **2\. State: HandshakeReceiveBattleState**

**File Location**: `src/game/handshake-states/receive-battle-state.cpp`

#### **Lifecycle Methods**

#### **1\.** `onStateMounted(Device *PDN)`

*   **Purpose**: Initializes the `HandshakeReceiveBattleState` by setting the match ID for Hunter players.
    
*   **Code**:
    
    ```
    void HandshakeReceiveBattleState::onStateMounted(Device *PDN) {
        if (player->isHunter()) {
            player->setCurrentMatchId(IdGenerator::GetInstance()->generateId());
        }
    }
    ```
    

#### **2\.** `onStateLoop(Device *PDN)`

*   **Purpose**: Listens for a valid incoming message. Upon receiving a message, it responds with the pre-registered response messages and sets a flag to transition to the next state (`SendRoleState`).
    
*   **Code**:
    
    ```
    void HandshakeReceiveBattleState::onStateLoop(Device *PDN) {
        string *incomingMessage = waitForValidMessage(PDN);
        if (incomingMessage != nullptr) {
            for (int i = 0; i < responseStringMessages.size(); i++) {
                PDN->writeString(&responseStringMessages[i]);
            }
            transitionToSendRoleState = true;
        }
    }
    ```
    

#### **3\.** `onStateDismounted(Device *PDN)`

*   **Purpose**: Resets the transition flag before dismounting the state.
    
*   **Code**:
    
    ```
    void HandshakeReceiveBattleState::onStateDismounted(Device *PDN) {
        transitionToSendRoleState = false;
    }
    ```
    

#### ***Transitions***

*   **Transition to SendRoleState**:
    
    *   The `HandshakeReceiveBattleState` transitions to the `SendRoleState` when the `transitionToSendRoleState` flag is set to `true`.
        
*   **Transition Code**::
    

```
bool HandshakeReceiveBattleState::transitionToSendRole() {
    return transitionToSendRoleState;
}
```

* * *

### **3\. State: HandshakeSendRoleState**

**File Location**: `src/game/handshake-states/send-role-state.cpp`

#### **Lifecycle Methods**

#### **1\.** `onStateMounted(Device *PDN)`

*   **Purpose**: Initializes the state by registering valid messages and setting up the role-based communication headers. No specific actions are performed when the state is mounted.
    
*   **Code**:
    
    ```
    void HandshakeSendRoleState::onStateMounted(Device *PDN) {
        // No initialization actions performed in this method.
    }
    ```
    

#### **2\.** `onStateLoop(Device *PDN)`

*   **Purpose**: Listens for incoming valid messages and responds with the current match and user ID. The response differs based on the player's role (Hunter or Bounty). Sets the transition flag to move to the `ReceiveRoleState`.
    
*   **Code**:
    
    ```
    void HandshakeSendRoleState::onStateLoop(Device *PDN) {
        string *incomingMessage = waitForValidMessage(PDN);
        if (incomingMessage != nullptr) {
            for (int i = 0; i < responseStringMessages.size(); i++) {
                PDN->writeString(&responseStringMessages[i]);
            }
            transitionToReceiveRoleState = true;
        }
    }
    ```
    

#### **3\.** `onStateDismounted(Device *PDN)`

*   **Purpose**: Resets the internal transition flag before dismounting the state.
    
*   **Code**:
    
    ```
    void HandshakeSendRoleState::onStateDismounted(Device *PDN) {
        transitionToReceiveRoleState = false;
    }
    ```
    

#### ***Transitions***

*   **Transition to ReceiveRoleState**:
    
    *   The `HandshakeSendRoleState` transitions to the `ReceiveRoleState` when the `transitionToReceiveRoleState` flag is set to `true`.
        
*   **Transition Code**:
    

```
bool HandshakeSendRoleState::transitionToReceiveRole() {
    return transitionToReceiveRoleState;
}
```

* * *

### **4\. State: HandshakeReceiveRoleState**

**File Location**: `src/game/handshake-states/receive-role-state.cpp`

#### **Lifecycle Methods**

1.  `onStateMounted(Device PDN)`
    
    **Purpose**: No specific initialization actions are required when this state is mounted.
    
    **Code**:
    
    ```
    void HandshakeReceiveRoleState::onStateMounted(Device *PDN) {
        // No initialization actions performed in this method.
    }
    ```
    
2.  `onStateLoop(Device PDN)`
    
    **Purpose**: Listens for valid incoming messages (e.g., `SEND_USER_ID` and `SEND_MATCH_ID`). It updates the player's current opponent ID and match ID based on the received data. Once both IDs are received, it sends a response message and sets the flag to transition to the final acknowledgment state.
    
    **Code**:
    
    ```
    void HandshakeReceiveRoleState::onStateLoop(Device *PDN) {
        string *incomingMessage = waitForValidMessage(PDN);
        if (incomingMessage != nullptr) {
            if (*incomingMessage == SEND_USER_ID) {
                string userId = PDN->readString();
                player->setCurrentOpponentId(userId);
            }
            if (*incomingMessage == SEND_MATCH_ID) {
                string matchId = PDN->readString();
                player->setCurrentMatchId(matchId);
            }
        }
    
        if (player->getCurrentMatchId() != nullptr && player->getCurrentOpponentId() != nullptr) {
            for (int i = 0; i < responseStringMessages.size(); i++) {
                PDN->writeString(&responseStringMessages[i]);
            }
            transitionToFinalAckState = true;
        }
    }
    ```
    
3.  `onStateDismounted(Device PDN)`
    
    **Purpose**: Resets the transition flag before the state is dismounted.
    
    **Code**:
    
    ```
    void HandshakeReceiveRoleState::onStateDismounted(Device *PDN) {
        transitionToFinalAckState = false;
    }
    ```
    

#### ***Transitions***

*   **Transition to HandshakeFinalAckState**:
    
    The HandshakeReceiveRoleState transitions to the HandshakeFinalAckState when both the current opponent ID and match ID are successfully received, and the `transitionToFinalAckState` flag is set to `true`.
    
*   **Transition Code**::
    
    ```
    bool HandshakeReceiveRoleState::transitionToFinalAck() {
        return transitionToFinalAckState;
    }
    ```
    

* * *

### **5\. State: HandshakeFinalAckState**

**File Location**: `src/game/handshake-states/final-ack-state.cpp`

#### **Lifecycle Methods**

1.  `onStateMounted(Device PDN)`
    
    **Purpose**: No specific initialization actions are performed when this state is mounted.
    
    **Code**:
    
    ```
    void HandshakeFinalAckState::onStateMounted(Device *PDN) {
        // No initialization actions performed in this method.
    }
    ```
    
2.  `onStateLoop(Device PDN)`
    
    **Purpose**: Listens for the final acknowledgment message from the connected device. Depending on the player's role, it expects to receive either `HUNTER_HANDSHAKE_FINAL_ACK` or `BOUNTY_HANDSHAKE_FINAL_ACK`. Once the expected message is received, it sets a flag indicating the handshake was successful.
    
    **Code**:
    
    ```
    void HandshakeFinalAckState::onStateLoop(Device *PDN) {
        string *incomingMessage = waitForValidMessage(PDN);
        if (incomingMessage != nullptr) {
            handshakeSuccessfulFlag = true;
        }
    }
    ```
    
3.  `onStateDismounted(Device PDN)`
    
    **Purpose**: Resets the internal handshake success flag before dismounting the state.
    
    **Code**:
    
    ```
    void HandshakeFinalAckState::onStateDismounted(Device *PDN) {
        handshakeSuccessfulFlag = false;
    }
    ```
    

#### ***Transitions***

*   **Transition to TerminalState**:
    
    The HandshakeFinalAckState transitions to the TerminalState when the handshake is successfully completed, as indicated by the `handshakeSuccessfulFlag` being set to `true`.
    
*   **Transition Code**::
    
    ```
    bool HandshakeFinalAckState::handshakeSuccessful() {
        return handshakeSuccessfulFlag;
    }
    ```
    

* * *

### **6\. State: HandshakeTerminalState**

**File Location**: `src/game/handshake-states/terminal-state.cpp`

#### **Lifecycle Methods**

1.  `onStateMounted(Device *PDN)`
    
    **Purpose**: This state represents the end of the handshake sequence. It performs minimal actions during mounting as it serves purely as a terminal endpoint. No specific initialization actions are performed.
    
    **Code**:
    
    ```
    void HandshakeTerminalState::onStateMounted(Device *PDN) {
        // No initialization actions performed in this method.
    }
    ```
    
2.  `onStateLoop(Device *PDN)`
    
    **Purpose**: No looping actions are performed in the terminal state. This state marks the conclusion of the handshake sequence and does not engage in any ongoing operations.
    
    **Code**:
    
    ```
    void HandshakeTerminalState::onStateLoop(Device *PDN) {
        // No looping actions performed in this state.
    }
    ```
    
3.  `onStateDismounted(Device *PDN)`
    
    **Purpose**: Since this is the terminal state, no specific cleanup is required. It marks the end of the handshake process and resets no additional flags or data.
    
    **Code**:
    
    ```
    void HandshakeTerminalState::onStateDismounted(Device *PDN) {
        // No dismount actions performed in this state.
    }
    ```
    

#### ***Transitions***

*   **Terminal State Check**:
    
    The `HandshakeTerminalState` is the final state in the handshake sequence. It includes a method to confirm its terminal status, always returning `true`.
    
*   **Transition Code**::
    
    ```
    bool HandshakeTerminalState::isTerminalState() {
        return true;
    }
    ```
    

* * *