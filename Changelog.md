**V1.5** (ongoing)

- [ ] Add automatic optimized mesh generation for the ground profile using CGAL
- [ ] Remove hard-coded constant in C++ and Python code whenever it is possible
- [ ] Add sensor drift
- [ ] Add a motor with an realistic internal dynamics converting voltage/current into torque
- [ ] Add motor delay
- [ ] Implement [differential transmission](http://docs.ros.org/indigo/api/transmission_interface/html/c++/classtransmission__interface_1_1DifferentialTransmission.html)

**V1.1** (done)

- [x] Add a motor object
- [x] Improve friction model with the ground to be more realistic

**V1.0** (done)

- [x] Add getters in Python for the C++ const variables
- [x] Add helpers for the conversion from body frame to world frame for the linear velocity and acceleration of the freeflyer.
- [x] Add full support of motor inertia in Engine computations
- [x] Return a dictionary for the sensor data instead of a set of matrices
- [x] Add support of user-defined ground profile.
- [x] Check torques in simulation

**V0.8-V0.9** (done)

- [x] Support both of Python2.7 and Python3.6
- [x] Improve option type handling from-to Python-C++
- [x] Provide an OpenAI Gym interface for multi CPU and GPU reinforcement learning (including rendering)
- [x] Successfully train the cartpole model using openAI baseline algorithms

**V0.7** (done)

- [x] Add a convenient controller class taking generic functor for command and internal dynamics as input
- [x] Rework Python bindings for more versatility and real isolation between open and closed source code

**V0.6** (done)

- [x] Add options to customize the urdf (move bodies' center of mass, and length ...etc)
- [x] Add support of flexible joints
- [x] Add support of external forces

**V0.5** (done)

- [x] Add raw data sensor mode
- [x] Add sensor noise, bias and delay
- [x] Add an option to enable/disable freeflyer addition to the URDF model
- [x] Add total system energy monitoring

**V0.4** (done)

- [x] Add a header to the CSV log file (cpp struct with field "header" and "data")
- [x] Try logging more data
- [x] Use log header instead of const variable to extract log information (Python)
- [x] Add support of binary tsv log export

**V0.3** (done)

- [x] Add an object "motor_encoder" as an additional sensor
- [x] The controller should be a class, initialized with a reference trajectory (C++)
- [x] Add finite update period options for controller and sensors

**V0.2** (done)

- [x] The controller should be a class, initialized with a reference trajectory (Python)
- [x] Python bindings to update the engine parameters on-the-fly without requiring to create a new engine and reload the URDF file.
- [x] Add utils to compute feedforward using dynamicsTeller
- [x] Achieve stable walking for rigid model without friction

**V0.1** (done)

- [x] More robust CMakeFiles
- [x] Add an optional parameter `--urdf, -u` and `--output, -o` to trajectory_tracking binary