# mpc

## Model Predictive Control (MPC)

Model Predictive Control (MPC) is an advanced control strategy that uses a mathematical model of a system to predict its future behavior over a finite time horizon. At every control step, MPC solves an optimization problem to determine the best control action while respecting system constraints. Only the first control action is applied before the optimization is repeated, making MPC adaptive to changing conditions.

<p align="center">
    <img src="assets/img/mpc_simple_diagram.png" alt="MPC Diagram" width="350">
</p>

### How MPC Works

Think of MPC like driving a car: instead of reacting only to what is directly in front of you, you continuously look ahead, predict how the car will respond to steering or braking, and adjust your actions based on the road ahead.

The MPC algorithm consists of four main steps:

1. **Prediction Model**
   - Uses a mathematical model of the system to predict future outputs over a fixed **prediction horizon**.

2. **Cost Function Optimization**
   - Solves an optimization problem to minimize a cost function, such as:
     - Tracking error from the desired reference
     - Excessive control effort
     - Rapid changes in control inputs

3. **Constraint Handling**
   - Explicitly enforces physical and operational constraints, including:
     - Maximum actuator inputs
     - Speed or torque limits
     - Temperature or pressure bounds
     - Safety constraints

4. **Receding Horizon Strategy**
   - Computes an optimal sequence of future control actions.
   - Applies **only the first control action**.
   - Advances the prediction horizon by one step and repeats the optimization using updated measurements.

### Benefits of MPC

- **Multivariable Control**
  - Handles Multiple-Input Multiple-Output (MIMO) systems where variables interact with one another.

- **Constraint Handling**
  - Naturally respects system limitations without requiring ad hoc safety logic.

- **Predictive Behavior**
  - Anticipates future disturbances and reference changes instead of reacting after they occur.

- **Optimal Performance**
  - Balances competing objectives such as tracking accuracy, control effort, and smooth actuator movement.

### MPC Control Loop

```text
Current State
      │
      ▼
Predict Future Outputs
      │
      ▼
Solve Optimization Problem
      │
      ▼
Optimal Control Sequence
      │
      ▼
Apply First Control Input
      │
      ▼
Measure New State
      │
      └──────────────► Repeat
```

