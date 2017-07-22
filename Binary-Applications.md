Singularity enables users to have full control of their environment. Singularity containers can be used to package entire scientific workflows, software and libraries, and even data

Singularity enables users to have full control of their environment of whatever host you are on. This includes [HPC](https://en.wikipedia.org/wiki/Supercomputer) interconnects, resource managers, file systems, GPUs and/or accelerators, etc.

Singularity does this by enabling several key facets:

- Encapsulation of the environment
- Containers are image based
- No user contextual changes or root escalation allowed
- No root owned daemon processes

Did you already invest in Docker? The Singularity software can import your Docker images without having Docker installed or being a superuser. Need to share your code? Put it in a Singularity container and your collaborator won’t have to go through the pain of installing missing dependencies. As the user, you are in control of the extent to which your container interacts with its host. There can be seamless integration, or little to no communication at all.

Go Read the [Quick Start](http://singularity.lbl.gov/quickstart) and [Overview](http://singularity.lbl.gov/about)