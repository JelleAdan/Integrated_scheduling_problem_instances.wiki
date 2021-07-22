The repository consists of 3 directories: `Factory` , `Solver` and `RPD Solutions`

The small-sized problem instances, designed for bench-marking purposes against a commercial solver can be found in the `Solver` directory. These are designed based on real world production data. The files in this directory are named `Data_x_y_z`, where `x` is the number of machines, `y` is the number of jobs and `z` is the number of maintenance activities

The larger-sized problem instances can be found in the `Factory` directory. These instances directly originate from real world factory schedules and comprise a wide variety of different problem sets (mix of machines, jobs, maintenance activities, non-zero start times). The files names are configured in a similar fashion as for the small-sized problem instances. Additionally, the files start with a number, which corresponds to the instances provided in Table 6 of the paper **Integrated maintenance and production scheduling** by _Michael Geurtsen, Jelle Adan and Alp Akcay_.

### Explanation datasets
The files from both directories have a similar structure. 

`R` 
Represents the residual time of the schedule, i.e. the non-zero start time. The machine is loaded until this time and the first job can only be scheduled after this time.

`P`
Represents the processing times of each job on each machine. Each row represents a machine. The columns represents the job numbers.

`PM`
Represents the processing times of each maintenance activity on each machine. Each row represents a machine. Each column represents the maintenance activity.

`ELEG`
Represents the eligibility of each job on each machine. A zero represents non-eligibility. Again, row equals machine, column equals job number.

`ELEG_PM`
Represents the eligibility of each maintenance on each machine. A zero represents non-eligibility. Again, row equals machine, column equals maintenance activity.

`MDS`
Represents the machine dependent setup time, i.e. the setup time in case a job is placed on the first position on the machine. Again, row equals machine, column equals job number.

`SDS`
Represents the sequence-dependent setup times. Here, for each machine separately, starting with `M_0` up to `M_X`, a matrix is provided, where both rows and columns represent a job number. An entry on the first row and fourth column represents the value of the sequence dependent setup time in case job #1 precedes job #4.

`S_PM`
Represents the setup time of the maintenance activities.

### Explanation provided solution
In the directory `RPD Solutions`, the to-date best found solutions to the larger-sized problem instances are provided. The solutions are represented by a schedule, where each row represents a machine. Then, the job and maintenance numbers and their corresponding sequences on the machines are provided. To distinguish between the job and maintenance activities, one must apply the following logic: The first `y` numbers correspond to the jobs and the last `z` numbers correspond to the maintenance activities. Example: if there are 76 jobs and 4 maintenance activities, then job numbers 0-75 represent the jobs and the numbers 76-79 represent the maintenance activities.

Additionally, it should be noted that for the case-study performed in the earlier mentioned paper, maintenance could only be scheduled between 6:00 and 20:00 and the start time of the schedule always starts at midnight 00:00:00. Also, schedules differ when the number of available resources varies. For these solutions, the number of available resources equals 1.

Also, because of only 1 available resources, the sequence with which the solutions are read and converted into a schedule to calculate the objective, matters. For this, the general logical rule applies: the schedule that seems most logical is the correct schedule (so no gap between a job and a maintenance activity on the same machine due to another maintenance activity on a different machine preceding the first-mentioned maintenance activity).