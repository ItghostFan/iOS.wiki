# Xcode命令行工具集
重点提一下，Xcode的命令行工具，支持`man`查阅工具使用文档。

## `xcode-select`
首先介绍这个工具，是因为这个工具能找到大部份的命令行工具。

**功能：**

1、`sudo`模式下，选择默认的Xcode。将会修改环境变量*DEVELOPER_DIR*。
```shell
sudo xcode-select --switch /Applications/Xcode.app/
```

2、安装Xcode的命令行工具。
```shell
xcode-select --install
```

## xcrun
## xcodebuild
## clang
## dwarfdump
## lipo
## atos
