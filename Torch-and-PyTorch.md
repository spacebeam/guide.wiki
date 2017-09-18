Torch is a scientific computing framework with wide support for machine learning algorithms that puts GPUs first. It is easy to use and efficient, thanks to [#LuaLang](https://twitter.com/hashtag/LuaLang?src=hash), and an underlying C/CUDA implementation.

A summary of core features:

- a powerful N-dimensional array
- linear algebra routines
- neural network, and energy-based models
- Fast and efficient GPU support
- Embeddable, with ports to iOS, Android and FPGA backends

Torch comes with a [large ecosystem of community-driven packages](https://github.com/torch/torch7/wiki/Cheatsheet) in machine learning, computer vision, signal processing, parallel processing, image, video and audio among others, and builds on top of the Lua community.

### PyTorch
PyTorch is a python package that provides two high-level features:

- Tensor computation (like numpy) with strong GPU acceleration
- Deep Neural Networks built on a tape-based autograd system

![alt text](http://pytorch.org/static/img/dynamic_graph.gif "autograd")

You can reuse your favorite python packages such as numpy, scipy and Cython to extend PyTorch when needed.

Usually one uses PyTorch either as:
- A replacement for numpy to use the power of GPUs.
- a deep learning research platform that provides maximum flexibility and speed