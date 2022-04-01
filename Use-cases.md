# HPC cloud use cases

Potential use cases (tentative):

- [ ] Container use: [notes: running docker](Running-Docker)
  - software packages are distributed as a container
  - manually-coded container (e.g. Dockerfile)
  - Spack-generated container

- [ ] Mounting OARC-supported storage to users' VMs
  - "Hoffman2-like" environments
    - environment Modules / Spack
    - read-only software stack directory mounting
    - software stack
    - How to maintain?
  - virtual networking and security

- [ ] GPU use cases
  - Both GCP and AWS support GPU computing, but availability varies

- [ ] Running multi-core (SMP) programs
  - example: WRF with MPI
  - R/Python calling Intel MKL

- [ ] Customized Jupyter notebooks to support individual use cases
  - preloaded packages? 
  - Automation

- [ ] Large job-array use cases
  - Job array size (M tasks) vs. cluster size (P cores)
     - M = P: trivial
     - M > P: scheduler needed
  - Setting a virtual cluster to run jobs
     - Automation
  - bursting

- [ ] Scientific visualization
  - remote rendering with GPU

- [ ] Spack-managed software stack used from VMs
  - build Spack-capable VMs

- [ ] Accessing data via Globus
  - transfer to individual VMs or to shared storage

Other tasks

- [ ] Performance benchmarks
  - [ ] stream
  - [ ] MPI benchmark
  - [ ] GPU benchmark
- [ ] Cost analysis

Networking and security

- If mounting additional storage on the VMs, use virtual networking?