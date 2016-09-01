[![Licence MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](https://github.com/AlexMili/torch-dataframe/blob/master/LICENSE)
[![Build Status](https://travis-ci.org/AlexMili/torch-dataframe.svg?branch=master)](https://travis-ci.org/AlexMili/torch-dataframe)

# Dataframe
Dataframe is a [Torch7][torch] class to load and manipulate tabular
data (e.g. Kaggle-style CSVs) inspired from [R's][R] and
[pandas'][pandas] [data frames][df].

[torch]: http://torch.ch/
[R]: https://cran.r-project.org/
[pandas]: http://pandas.pydata.org/
[df]: https://github.com/mobileink/data.frame/wiki/What-is-a-Data-Frame%3F

As of release 1.5 it fully supports the [torchnet][thnet] data structure. It also has custom iterators to convenient integration with torchnet's engines, see the [mnist example][thnet_mnist]. As of release 1.6 it has changed the internal storage to tensor

[thnet]: https://github.com/torchnet/torchnet
[thnet_mnist]: https://github.com/AlexMili/torch-dataframe/blob/master/examples/mnist_example.lua

For a quick overview of the package, check out the [README](https://github.com/AlexMili/torch-dataframe/blob/readme/README.md)

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Requirements](#requirements)
- [Installation](#installation)

<!-- /TOC -->

## Requirements

- [torch][torch]
- [torchnet][thnet]
- [csvigo][csvigo]
- [luafilesystem][lfs]
- [paths][paths]
- [tds][tds]
- [threads][threads]
- [argcheck][argcheck]

[csvigo]: https://github.com/clementfarabet/lua---csv
[lfs]: https://keplerproject.github.io/luafilesystem/
[paths]: https://github.com/torch/paths
[tds]: https://github.com/torch/tds
[threads]: https://github.com/torch/threads
[argcheck]: https://github.com/torch/argcheck

## Installation

The simplest way to install the package is via luarocks:

```bash
luarocks install torch-dataframe
```

If you want the development version you can add the `scm-1` version:

```bash
luarocks install torch-dataframe scm-1
```

You can also clone this repository and use `make`:

```bash
git clone https://github.com/AlexMili/torch-dataframe
cd torch-dataframe
luarocks make rocks/torch-dataframe-scm-1.rockspec
```
