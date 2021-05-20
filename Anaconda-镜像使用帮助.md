### 快速使用

修改或创建 `$HOME/.condarc` 文件（Windows 为 `%USERPROFILE%\.condarc` 文件），并对应修改如下内容

```yaml
channels:
  - defaults

default_channels:
  - https://mirrors.xjtu.edu.cn/anaconda/pkgs/main
  - https://mirrors.xjtu.edu.cn/anaconda/pkgs/r

custom_channels:
  pkgs/pro: https://mirrors.xjtu.edu.cn/anaconda
```

修改完成后，务必使用 `conda clean -i` 命令清理缓存索引，以确保使用镜像站分发的索引

### 完全配置（现有镜像列表，使用时根据需要解除注释）

> 注：目前未对 `nvidia` 仓库进行镜像，因此在安装 `CUDA 11.1` 版本的 `PyTorch` 时，对部分包无法进行加速。

```yaml
# channels (sequence: primitive)
#   aliases: channel
#   env var string delimiter: ','
#   The list of conda channels to include for relevant operations.
# 
channels:
  - defaults

# default_channels (sequence: primitive)
#   env var string delimiter: ','
#   The list of channel names and/or urls used for the 'defaults'
#   multichannel.
# 
default_channels:
  # - https://mirrors.bfsu.edu.cn/anaconda/pkgs/free
  - https://mirrors.bfsu.edu.cn/anaconda/pkgs/main
  # - https://mirrors.bfsu.edu.cn/anaconda/pkgs/mro
  # - https://mirrors.bfsu.edu.cn/anaconda/pkgs/msys2
  # - https://mirrors.bfsu.edu.cn/anaconda/pkgs/pro
  - https://mirrors.bfsu.edu.cn/anaconda/pkgs/r

# custom_channels (map: primitive)
#   A map of key-value pairs where the key is a channel name and the value
#   is a channel location. Channels defined here override the default
#   'channel_alias' value. The channel name (key) is not included in the
#   channel location (value).  For example, to override the location of
#   the 'conda-forge' channel where the url to repodata is
#   https://anaconda-repo.dev/packages/conda-forge/linux-64/repodata.json,
#   add an entry 'conda-forge: https://anaconda-repo.dev/packages'.
# 
custom_channels:
  # pkgs/free: https://mirrors.xjtu.edu.cn/anaconda
  # pkgs/mro: https://mirrors.xjtu.edu.cn/anaconda
  # pkgs/msys2: https://mirrors.xjtu.edu.cn/anaconda
  pkgs/pro: https://mirrors.xjtu.edu.cn/anaconda
  # Paddle: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # auto: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # biobakery: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # bioconda: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # c4aarch64: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # caffe2: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # conda-forge: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # deepmodeling: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # dglteam: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # fastai: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # fermi: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # idaholab: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # intel: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # matsci: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # menpo: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # mordred-descriptor: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # msys2: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # numba: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # ohmeta: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # omnia: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # peterjc123: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # plotly: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # psi4: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # pytorch: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # pytorch-test: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # pytorch3d: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # pyviz: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # qiime2: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # rapidsai: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # rdkit: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # simpleitk: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # stackless: https://mirrors.xjtu.edu.cn/anaconda/cloud
  # ursky: https://mirrors.xjtu.edu.cn/anaconda/cloud
```
