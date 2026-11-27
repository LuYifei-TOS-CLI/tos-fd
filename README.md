# fd for TerraMaster TOS

在终端使用 fd 按名称、类型或扩展名查找文件和目录。 上游开发者为 The fd developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

从 [Releases](https://github.com/LuYifei-TOS-CLI/tos-fd/releases) 下载与 TNAS 架构对应的 Deb 和 SHA256SUMS，核对摘要后在 TOS 应用中心手动安装。将示例路径替换为自己的目录。

```sh
fd --type f --extension jpg . /要搜索的目录
```

## 隐私与来源

搜索在 TNAS 上按当前用户的文件权限执行，匹配路径输出到终端。 TOS 安装包使用 [上游项目](https://github.com/sharkdp/fd) 发布的 Linux 可执行文件，按 soarpkgs 的版本清单校验 SHA-256，随包提供许可证。通过应用中心可卸载命令行工具。
