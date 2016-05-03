[![Licence MIT](https://img.shields.io/badge/Licence-MIT-green.svg)](https://github.com/AlexMili/torch-dataframe/blob/master/LICENSE)
[![Build Status](https://travis-ci.org/AlexMili/torch-dataframe.svg?branch=master)](https://travis-ci.org/AlexMili/torch-dataframe)

# Dataframe
Dataframe is a [Torch7]((http://torch.ch/)) class to load and manipulate tabular data (e.g. Kaggle-style CSVs)
inspired from [R's](https://cran.r-project.org/) and [pandas'](http://pandas.pydata.org/)
[data frames](https://github.com/mobileink/data.frame/wiki/What-is-a-Data-Frame%3F).

For a quick overview of the package, check out the [README](https://github.com/AlexMili/torch-dataframe/blob/readme/README.md)

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Requirements](#requirements)
- [Installation](#installation)

<!-- /TOC -->

## Requirements
- [torch](http://torch.ch/)
- [csvigo](https://github.com/clementfarabet/lua---csv)
- [luafilesystem](https://keplerproject.github.io/luafilesystem/)

## Installation
You can clone this repository or directly install it through luarocks:

```bash
git clone https://github.com/AlexMili/torch-dataframe
cd torch-dataframe
luarocks make
```

or

```bash
luarocks install torch-dataframe
```