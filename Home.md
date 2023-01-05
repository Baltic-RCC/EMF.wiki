# Business Process
## Overview
![RSC EMF protsess-FUTURE drawio](https://user-images.githubusercontent.com/11408965/210733092-81fdea1e-f6c2-4df9-b9ab-e340d4847897.svg)
## IGM Validation
Incoming IGM-s need to be validated by EMF tool, to ensure that:
 - The IGM can be imported to the tool
 - It is possible to solve the LoadFlow
 - To provide feedback for TSO-s on QAS portal

IGM validation process should run continuously:
 - To give TSO-s continuous and timely feedback on their IGM, witch enables them to update or fix IGM before the merging process starts
 - To achieve better performance during the merging process, as all IGM-s would be already validated by that time


## IGM Replacement
If IGM is deemed unusable:
 - TSO can either send a new IGM before the gate closure or
 - RCC can use replacement logic to use an older IGM from different timestamp or process

## CGM creation
### Merging
### Scaling
## Relevant references


# Logical Components
## Overview
![RSC EMF protsess-FUTURE drawio](https://user-images.githubusercontent.com/11408965/210733092-81fdea1e-f6c2-4df9-b9ab-e340d4847897.svg)
## Loadflow Tool
## Task Scheduler
## Task Manager
## Metadata and Data Storage
## Service Bus
## EDX integration
## OPDM integration

# Technology stack
## POC
## Target