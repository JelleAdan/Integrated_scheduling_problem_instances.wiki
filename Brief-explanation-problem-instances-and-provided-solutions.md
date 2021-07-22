The repository consists of 3 directories: `Factory` , `Solver` and `RPD Solutions`

The small-sized problem instances, designed for bench-marking purposes against a commercial solver can be found in the `Solver` directory. These are designed based on real world production data. The files in this directory are named `Data_x_y_z`, where `x` is the number of machines, `y` is the number of jobs and `z` is the number of maintenance activities

The larger-sized problem instances can be found in the `Factory` directory. These instances directly originate from real world factory schedules and comprise a wide variety of different problem sets (mix of machines, jobs, maintenance activities, non-zero start times). The files names are configured in a similar fashion as for the small-sized problem instances. Additionally, the files start with a number, which corresponds to the instances provided in Table 6 of the paper **Integrated maintenance and production scheduling** by _Michael Geurtsen, Jelle Adan and Alp Akcay_.


The files from both directories have a similar structure.