# 定时助手

本仓库托管 Windows 应用「定时助手」的版本元数据。

客户端通过读取 `version.json` 的 raw 地址检查更新：

https://raw.githubusercontent.com/etyeweb/dingshi-zhushou/main/version.json

发布新版本时，将安装包上传到 [GitHub Releases](https://github.com/etyeweb/dingshi-zhushou/releases)，并同步更新根目录的 `version.json`（版本号、说明、下载地址与发布日期）。
