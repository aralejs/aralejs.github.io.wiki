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

## 初始化组件

### 创建目录结构

```
$ mkdir xxx
$ cd xxx
$ spm init
```

### 提交到 github

组件放到自己的 github 账号下，完成后再 transfer 到 aralejs。

## 开发组件

### 修改 [package.json](https://github.com/seajs/spm/wiki/package.json)

主要修改 `dependencies`，为所依赖组件以及版本，这个参数在开发过程中需要。

### 开发 demo

demo 文件为 `examples/index.md`，通过 nico 生成 html 文件。

页面写 js 用下面的方式，会同时生成源码和转义后的代码

```
  ```javascript
  seajs.use('../src/xxx', function(xxx) {

  })
  ```
```

### 使用 nico 进行开发

  