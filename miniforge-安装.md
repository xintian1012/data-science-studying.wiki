配置路径(https://www.cnblogs.com/feffery/p/18158285)

下载地址https://github.com/conda-forge/miniforge

2. 下载jupyter notebook
在Miniforge的终端运行以下代码
mamba install -c conda-forge notebook
3. 切换conda环境
在Anaconda的终端运行以下 代码
- 找到环境路径
conda info --envs
找到Mambaforge的路径
- 切换路径
conda activate Mambaforge的路径
4. 打开jupyter notebook
在Miniforge的终端运行

#两种安装包的方式都可以
mamba install ……
pip install ……

  2. Pandas 读取Excel的时候会依赖 openpyxl
      需要下载openpyxl包 不然会报错
mamba install openpyxl


