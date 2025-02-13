Welcome to the **Portable Data Node (PDN) Project Wiki**. This wiki serves as the primary resource for developers, contributors, and users to understand the architecture, design, and technical implementation of the PDN system. The goal of this documentation is to provide a clear, accurate, and structured view of the PDN's internal components, state machine logic, device abstraction, serial communication, and unit testing framework.

This wiki is designed to be a **developer-first guide**, ensuring every technical detail is backed by **real, verifiable code references** with clear file paths and method definitions.

---

### **What is the Portable Data Node (PDN)?**

The **Portable Data Node (PDN)** is a modular, embedded device designed to support custom applications and hardware integration. It operates as a flexible state machine that manages device interactions, user inputs, serial communication, and gameplay logic in a structured and maintainable way.

The PDN leverages a multi-layered architecture consisting of:

- **State Machines**: Core control logic for managing gameplay, handshake processes, and device states.
- **Device Abstraction**: A set of abstract classes (`Device`, `Display`, `Button`, etc.) that enable interaction with hardware components.
- **Serial Communication**: Handles input/output data exchange with other devices.
- **Unit Testing Framework**: Provides test coverage for core logic, ensuring system reliability and correctness.

---

### **Purpose of this Wiki**

The purpose of this wiki is to provide **technical clarity and accuracy** for developers working on the PDN. Each component of the system is broken down into specific sections, each focusing on one part of the system. The documentation avoids assumptions and provides only factual, code-referenced explanations.

This wiki will cover the following core areas:

1. **State Machines**: How the PDN manages state transitions, lifecycle events, and on-state logic.
2. **Device Abstraction**: Explanation of key device-related classes like `Device`, `Button`, `Display`, and `Haptics`.
3. **Serial Communication**: How the system reads, writes, and processes serial messages.
4. **Unit Testing Framework**: How to test the PDN system using the unit testing structure built into the code.

---

### **Core Concepts**

To navigate the PDN's system architecture, it's important to understand the following key concepts:

- **State Machine Architecture**: The heart of the PDN's control flow. The state machine logic determines how and when the device transitions from one state to another.
- **State Lifecycle Methods**: Each state has a lifecycle made up of three core methods:
    - **`onStateMounted`**: Invoked when the state becomes active.
    - **`onStateLoop`**: Continuously called while the state is active.
    - **`onStateDismounted`**: Called when the state is no longer active.
- **Device Abstraction**: A layered abstraction that allows the PDN to control buttons, LEDs, displays, vibration motors, and more.
- **State-Specific Serial Communication**: Certain states may have specific serial communication logic. Messages are validated, received, and sent according to the current state's logic.
- **Unit Testing and Test Structure**: The PDN includes unit tests that ensure each state, transition, and method behaves correctly.

---

### **How This Wiki is Structured**

This wiki is organized into the following key sections, each focusing on a specific component of the PDN system: ***WIP***



---

### **Who is This Wiki For?**

This wiki is intended for:

- **Developers** who are writing, debugging, or extending PDN state machines, devices, or serial communication.
- **Contributors** who want to enhance the system, create new states, or add support for additional devices.
- **Test Engineers** who need to ensure PDN components are reliable and error-free.
- **Technical Reviewers** who require a clear and concise explanation of the PDN system.

If you’re a developer looking to understand how the PDN system works, this wiki will guide you through each component of the system step-by-step.

