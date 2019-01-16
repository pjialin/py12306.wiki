# macOS安装部署教程

### 环境配置

macOS默认的`python`版本为`2.7.X`，项目运行需要`python3`环境，因此首先安装`python3`。推荐使用`Homebrew`安装：

```bash
brew install python3
```

如果你没有安装`Homebrew`，请查阅[Homebrew安装教程](https://brew.sh/)。


然后获取代码：

```bash
git clone https://github.com/pjialin/py12306
```

如果代码获取速度慢可以从百度云下载镜像*（正在上传）*

进入项目目录，安装依赖：

```bash
cd <path for yourself>/py12306
pip3 install --user -r requirements.txt
```

此处注意`pip`命令的版本，使用`pip -V`和`pip3 -V`确定版本确实为`python3`：

```bash
pip -V
#pip 18.1 from /Library/Python/2.7/site-packages/pip-18.1-py2.7.egg/pip (python 2.7)
pip3 -V
#pip 18.1 from /usr/local/lib/python3.7/site-packages/pip (python 3.7)
```

### 配置修改

从配置样例中拷贝一份用来修改：

```bash
cp env.py.example env.py
```
