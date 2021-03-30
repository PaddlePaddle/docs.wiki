# 飞桨API特殊实现

此文件记录了飞桨一些特殊API的文档路径：

|  API名称 | API推荐别名 |  英文API文档源文件 | API真实实现 |
| --- | --- | --- | --- |
| abs | paddle.abs | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/abs_op.cc#L55)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L196) | paddle.fluid.layers.abs |
| acos | paddle.acos | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L344)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L261) | paddle.fluid.layers.acos |
| asin | paddle.asin | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L358)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L287) | paddle.fluid.layers.asin |
| atan | paddle.atan | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L374)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L143) | paddle.fluid.layers.atan |
| ceil | paddle.ceil | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L219)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L209) | paddle.fluid.layers.ceil |
| cos | paddle.cos | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L233)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L235) | paddle.fluid.layers.cos |
| cosh | paddle.cosh | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L265)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L300) | paddle.fluid.layers.cosh |
| CPUPlace | paddle.CPUPlace | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L1533) | paddle.fluid.core.CPUPlace |
| CUDAPinnedPlace | paddle.CUDAPinnedPlace | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L1555) | paddle.fluid.core.CUDAPinnedPlace |
| CUDAPlace | paddle.CUDAPlace | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L1392) | paddle.fluid.core.CUDAPinnedPlace |
| cumsum | paddle.cumsum | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L488) | paddle.fluid.layers.cumsum |
| exp | paddle.exp | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L172)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L117) | paddle.fluid.layers.cosh |
| floor | paddle.floor | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L226)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L222) | paddle.fluid.layers.floor |
| reciprocal | paddle.reciprocal | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L287)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L339) | paddle.fluid.layers.reciprocal |
| round | paddle.round | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L272)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L326) | paddle.fluid.layers.round |
| rsqrt | paddle.rsqrt | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L210)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L183) | paddle.fluid.layers.rsqrt |
| sin | paddle.sin | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L251)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L274) | paddle.fluid.layers.sin |
| sinh | paddle.sinh | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L258)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L313) | paddle.fluid.layers.sinh |
| sqrt | paddle.sqrt | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L200)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L170) | paddle.fluid.layers.sqrt |
| square | paddle.square | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L330)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L352) | paddle.fluid.layers.sqrt |
| XPUPlace | paddle.XPUPlace | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L1472) | paddle.fluid.core.XPUPlace |
| sigmoid | paddle.nn.functional.sigmoid | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/operators/activation_op.cc#L158)、[示例代码](https://github.com/PaddlePaddle/Paddle/blob/develop/python/paddle/fluid/layers/ops.py#L89) | paddle.fluid.layers.sigmoid |
| BuildStrategy | paddle.static.BuildStrategy | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L2255) | paddle.fluid.compiler.BuildStrategy |
| ExecutionStrategy | paddle.static.ExecutionStrategy | [文档](https://github.com/PaddlePaddle/Paddle/blob/develop/paddle/fluid/pybind/pybind.cc#L2093) | paddle.fluid.compiler.ExecutionStrategy |



