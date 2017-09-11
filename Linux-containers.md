Singularity enables [SHA/OS](https://shaos.ws) users to have full control of their environment of whatever host you are on. This includes [HPC](https://en.wikipedia.org/wiki/Supercomputer) interconnects, resource managers, file systems, GPUs and/or IoT devices, etc.

Singularity containers are used to package entire scientific workflows, software and libraries, and even datasets.

Singularity does this by enabling several keys:

- Encapsulation of the environment
- Containers are image based
- No user contextual changes or root escalation allowed
- No root owned daemon processes

Did you already invest in Docker? The Singularity software can import your Docker images without having Docker installed or being a superuser. 

Need to share your work? Put it in a [hypercube](https://github.com/nonsensews/cube-cli/tree/master/index) .conf file and your collaborators won’t have to go through the pain of installing missing dependencies. As the user, you are in control of the extent to which your container interacts with its host. There can be seamless integration, or little to no communication at all.

Go Read the [Quick Start](http://singularity.lbl.gov/quickstart) and [About](http://singularity.lbl.gov/about)