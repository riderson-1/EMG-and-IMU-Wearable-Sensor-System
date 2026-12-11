# EMG-and-IMU-Wearable-Sensor-System
Development of an Embedded Real-Time Sensor System for Human Motion Detection - Master’s Thesis in Automation and Electrical Engineering at Aalto University.

A wearable acquisition system for 16-channel surface EMG (dual ADS1299) and
IMU data (BHI360), built around an nRF5340 running Zephyr RTOS. Data is
streamed live to a PC over USB or BLE and recorded to a microSD card.

The project's internal name was "Sokosti", after the highest peak in the Saariselkä fjell area in Finnish Lapland.

## Repository contents

| Folder | Contents |
|---|---|
| [`sokosti-hardware/`](sokosti-hardware) | Altium Designer project of the main board (schematics, PCB, libraries), plus fabrication outputs: Gerbers, NC drill, BOM, STEP model, schematic and assembly PDFs. |
| [`sokosti/`](sokosti) | Zephyr board definition for the custom nRF5340 board (`boards/Nordic/Sokosti_nRF5340`). |
| [`sokosti_system_integration_test/`](sokosti_system_integration_test) | Firmware: ADS1299 and BHI360 drivers, acquisition threads, USB CDC / BLE NUS streaming and SD-card logging. |
| [`Sokosti_tools/`](Sokosti_tools) | PC-side Python tools: live acquisition, data conversion, plotting, and the benchtop and application test analysis pipelines. See its [README](Sokosti_tools/README.md). |

Measurement data is not included.
