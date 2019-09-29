# CLUSTERING:
![](https://github.com/G-division-2019-2020-odd/Repo-12/blob/master/FUNCTION%20TREEE.png)


 

# INTERACTION OF SUBSYSTEM:

## SUBSYSTEM INVOLVED:
* Power unit
* Design Upload unit
* Carving Operation unit
* Movement unit

| SUB UNITS | FLOW | DESIGN UPLOAD | CARVING OPERATION | MOVEMENT | JUSTIFICATION |
| --------- | ---- | ------------ | --------------- | -------- | ------------- |
|Power| Energy | Yes | Yes | Yes | Power is required to upload the design, carve and for movement |
|     | Material | No | No | No | There is no material flow from power unit to any other unit |
|     | Data | Yes | No | No | Power is required for data of design to be uploaded into the machine |

| SUB UNITS  | FLOW | DESIGN UPLOAD | CARVING OPERATION | MOVEMENT | JUSTIFICATION |
| --------- | ---- | ------------ | --------------- | -------- | ------------- |
| Design Upload |  Energy | Yes | Yes | Yes | Energy is required to synchronize the Design with the other sub unit |
|               |Material | No | Yes | Yes | Design need to be uploaded for to start movement and carving process |
|     | Data | Yes | No | Yes | Data is required for the design to be uploaded from the computer to movement and carving subsystem |

| SUB UNITS  | FLOW | DESIGN UPLOAD | CARVING OPERATION | MOVEMENT | JUSTIFICATION |
| --------- | ---- | ------------ | --------------- | -------- | ------------- |
| carving operation |  Energy | Yes | Yes | Yes | All the sub systems need current energy to flow |
|     | Material | No | No | Yes | Carving operation is executed on the material by moving in 3 axis direction |
|     | Data | no| Yes | Yes | Movement and design upload unit need to be in sync for the carving operations to begin |

| SUB UNITS  | FLOW | DESIGN UPLOAD | CARVING OPERATION | MOVEMENT | JUSTIFICATION |
| --------- | ---- | ------------ | --------------- | -------- | ------------- |
| Movement |  Energy | Yes | Yes | Yes | All the sub systems need current energy to flow |
|     | Material | No | No | Yes | Carving operation is executed on the material by moving in 3 axis direction |
|     | Data | Yes | Yes | No | Power and design uploading must happen for the movement to take place above the wax block |