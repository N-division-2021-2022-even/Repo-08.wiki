# Assign weights to the objectives
| Objectives            | Weights |
|-----------------------|---------|
| Safety                | 6       |
| Ease of use           | 9       |
| Portability           | 5       |
| Use of standard parts | 8       |
| Cost                  | 7       |

# Write pugh chart for the four alternative designs shown in figures 
| Design Objectives     | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-----------------------|---------|----------|----------|----------|----------|
| Safety                | 6       | +        | +        | +        | -        |
| Ease of use           | 9       | +        | +        | ++       | 0        |
| Portability           | 5       | +        | 0        | 0        | 0        |
| Use of standard parts | 8       | ++       | ++       | +        | +        |
| Cost                  | 7       | ++       | ++       | +        | ++       |
| Score(+)              |         | 50       | 45       | 39       | 22       |
| Score (-)             |         | 0        | 0        | 0        | -6       |
| Total                 |         | 50       | 45       | 39       | 16       |

# Justification for the scores given
| Design No. | Objective             | Score Allocated |                    Justification for the Score                   |
|------------|-----------------------|:---------------:|:----------------------------------------------------------------:|
|      1     | Safety                | 6               | Because the punching machine is in the box                       |
|            | Ease of Use           | 9               | It does the task by just inserting the paper                     |
|            | Portability           | 5               | Due to small size it is easy to move                             |
|            | Use of Standard Parts | 16              | All the motors and sensors used are of standard quality          |
|            | Cost                  | 14              | due to less number of parts it is  cost effective                |
|      2     | Safety                | 6               | because it is automatically taking the paper                     |
|            | Ease of Use           | 9               | It does the task by just inserting the paper                     |
|            | Portability           | 0               | due to electrical connection and size it is difficult to move it |
|            | Use of Standard Parts | 16              | All the motors and sensors used are of standard quality          |
|            | Cost                  | 14              | due to less number of parts it is  cost effective                |
|      3     | Safety                | 6               | Because the punching machine is in the box                       |
|            | Ease of Use           | 18              | it has simple mechanism                                          |
|            | Portability           | 0               | due to extra weight                                              |
|            | Use of Standard Parts | 8               | all parts are standard                                           |
|            | Cost                  | 7               | due to some heavy springs it costs a bit high                    |
|      4     | Safety                | -6              | Because gears are outside                                        |
|            | Ease of Use           | 0               | its mechanism is complex                                         |
|            | Portability           | 0               |  due to heavy gears it is heavy                                  |
|            | Use of Standard Parts | 8               | all the gears used are standard                                  |
|            | Cost                  | 14              | due to less number of parts it is  cost effective                |
# Subsystem list
| Sl. no. | Subsystem           |
|---------|---------------------|
| 1.      | Paper handling unit |
| 2.      | Punching unit       |
| 3.      | Interphase unit     |

# Interaction details

| Subsystem 1 | Subsystem 2 | Subsystem 3 | Subsystem 4 |
|-------------|-------------|-------------|-------------|
| Spatial     |             |             |             |
| Data        |    y        |    y        |    y        |
| Material    | y           | y           | y           |

| Subsystem 2 | Subsystem 1 | Subsystem 2 | Subsystem 3 |
|-------------|-------------|-------------|-------------|
| Spatial     |             |             |             |
| Data        | y           |             | y           |
| Material    | y           |             | y           |

| Subsystem 3 | Subsystem 1 | subsystem 2 |  subsystem 3 |
|-------------|-------------|-------------|--------------|
| Spatial     |             |             |              |
| Data        | NA          | y           |              |
| Material    | y           | y           |              |
