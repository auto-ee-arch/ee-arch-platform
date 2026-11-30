# Arction reference platform

This repository owns the compute targets, capacities and network connectivity for the synthetic door-status scenario. `models/model.yaml` defines the central high-performance computer, front zonal ECU, vehicle Ethernet and body CAN network. The vehicle integration repository owns allocations and the communication mappings that use these resources.

Build and validate the complete model from the [vehicle repository](../ee-arch-vehicel-model1/README.md). Its manifest and lockfile select an exact platform package tag, such as `v1.0.0`.
