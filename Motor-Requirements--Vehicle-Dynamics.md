### Rough Data on Vehicle Dynamics and Power
You can access the rough data for vehicle dynamics and power via this [Excel sheet](https://michiganstate-my.sharepoint.com/:x:/g/personal/naikveda_msu_edu/EaaA9f3DzYVGrdPIyQyapIIB02D33RFcVPveVDA8WmemoA?e=HTR76Q).

### Motor Specifications

Here is a quick visual representation of the motor specifications:

<details>
  <summary>Motor Specifications</summary>

  ![Motor Specs](https://github.com/user-attachments/assets/fad3ff34-4b5f-458b-b847-1d01ae0d5645)

  This diagram outlines the motor characteristics crucial for interfacing with the controller and achieving desired performance.

</details>


This diagram outlines the motor characteristics crucial for interfacing with the controller and achieving desired performance.

### System-Level Block Diagram

Below is a system-level block diagram showing the interactions between various components in the motor control system:
```mermaid
graph TD;
  
    subgraph "Motor Control System"
        E[F302R8 MCU based control API] <--> I[Motor Control API];
        I --> J[Custom Motor Controller Board];
    end
    J --> D[Marand Motors x2];
    D --> A[Car];
    E <-->|CAN BUS| F[Vehicle Controller prev. DCS];
    H[Driver/User] --> F;
    A -->|Feedback-human| H;
    
    click F "https://github.com/MSU-Solar/motor_controller_schip/issues/2" "Related Issue"
    click I "https://www.st.com/en/development-tools/motor-control-workbench.html" "Motor Control Workbench"

```

#### Description:
- **Motor Controller**: Interfaces with two Marand motors, controlling power and feedback.
- **CAN Information**: The motor controllers receive CAN bus information from the vehicle controller, previously managed by the Driver Control System (DCS).
- **Vehicle Controller (DCS)**: Reads analog input values from the driver/user and packages this data into CAN frames for communication with the motor controllers.
- **Motor Control Board**: Powered by the F302R8 MCU, utilizing the Motor Control API generated through ST's Motor Control Workbench. This API aids in setting up custom control algorithms and interfacing with the vehicle's system.

### Useful Resources:
- **Motor Control API**: Explore the Motor Control API [here](https://www.st.com/en/development-tools/motor-control-workbench.html) or https://github.com/MSU-Solar/motor_controller_schip/issues/3.
- **GitHub Issue for Motor Controller Board Setup**: Review relevant issues and progress on the motor controller board setup https://github.com/MSU-Solar/motor_controller_schip/issues/2.

### Additional Notes:
- The motor controller firmware utilizes a custom control code, automatically generated using ST's Motor Control SDK. This ensures robust communication between the motor controller and the rest of the vehicle’s systems, optimizing the overall performance.
