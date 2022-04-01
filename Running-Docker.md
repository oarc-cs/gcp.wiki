# Running a Docker image

2021-01-22

While it is possible to use the container-optimized VM, it is recommended to launch a general-purpose VM (e.g. Ubuntu or Redhat) and configure it to run Docker. This approach allows the users to have the easy control over various aspects of an VM of a familiar OS.

2021-01-25

## Example Task: Deploy a Spack.io image to Compute Engine

### Step 1: Find the "Create VM Instances" Page

![Find where to create a VM 01](https://user-images.githubusercontent.com/5659893/105747358-89fd2800-5ef5-11eb-9d1d-44b85bcdefc1.png)

![Find where to create a VM 02](https://user-images.githubusercontent.com/5659893/105749631-87e89880-5ef8-11eb-9ced-c86256c3a3b0.png)

### Step 2: Create a VM Instance

![Create a VM 01](https://user-images.githubusercontent.com/5659893/105760857-30055e00-5f07-11eb-906c-149f0a8fe9f4.png)

![Create a VM 02](https://user-images.githubusercontent.com/5659893/105761141-99856c80-5f07-11eb-9cd3-967c7afd81ed.png)

* **NOTE (1)**: in most cases which we want to go into the container's bash shell to run stuffs, we need to click to expand the options in the step `7` to enable the environment for STDIN and pseudo-TTY. For example, for the `spack/centos7` image, we need to do:

![Create a VM 02 - sub 01](https://user-images.githubusercontent.com/5659893/105763362-8c1db180-5f0a-11eb-94cd-8f26068d47aa.png)

* **NOTE (2)**: in the cases which we need to open some port for the container (e.g. to run http/https server, etc.), we need to expand the options in the step `7` again and type in the port forwarding command in the command field. 

![Create a VM 02 - sub 02 - open port](https://user-images.githubusercontent.com/451425/105614677-995a6500-5d7f-11eb-8d4d-afc227c4b5fb.png)

More configuration work might be needed to setup in the `VPC Network` -> `Firewall` section and applying the firewall rule in the `networking` options in step `9`, _which we haven't figured out a working example yet..._

### Step 3: Run the image

![Run the VM](https://user-images.githubusercontent.com/5659893/105760930-4b706900-5f07-11eb-82ca-51d42c842726.png)
