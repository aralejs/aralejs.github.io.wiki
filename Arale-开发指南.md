## 初始化环境

### 安装 spm

spm 为包管理工具，可提供打包，部署的功能。

使用最新的 spm，由于还未提交到 npm 上，所以使用源码安装

```
$ git clone https://github.com/seajs/spm.git
$ cd spm
$ sudo npm install ./ -g
```

安装完成后查看版本

```
$ spm -v
v0.8.0-dev
```

### 安装 nico

nico 为 arale 的文档工具，也可以在调试时使用。

```
$ git clone https://github.com/alipay/nico.git
$ cd nico
$ sudo python setup.py install
```

## 

```
mkdir xxx
cd xxx
spm init
```