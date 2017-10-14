[Singularity](http://singularity.lbl.gov) enables [SHA/OS](https://shaos.ws) users to have full control of their environment on whatever host they are on. This includes [HPC](https://en.wikipedia.org/wiki/Supercomputer), resource managers, file systems, GPUs and/or IoT devices, etc.

Containers are used to package entire scientific workflows, software and libraries, and datasets.

Singularity does this by enabling several keys:

- Encapsulation of the environment
- Containers are image based
- No user contextual changes or root escalation allowed
- No root owned daemon processes

Did you already invest in Docker? The Singularity software can import your Docker images without having Docker installed or being a superuser. 

As the user, you are in control of the extent to which your container interacts with its host. There can be seamless integration, or little to no communication at all.

Go Read the [Quick Start](http://singularity.lbl.gov/quickstart) and [About](http://singularity.lbl.gov/about)