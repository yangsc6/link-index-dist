# 曾山软件园 · 公开分发产物

本仓库**只放自动生成的产物**，请勿手动修改：每次构建都会整仓覆盖。

- 上游源仓库：`yangsc6/link-index`（私有）
- 构建：上游 GitHub Actions 完成后自动推送到这里
- 内容：`source.json`、`source-accel.json`、`sources/`、`icons/`、`assets/`、`Report.md`

## 订阅地址

**每个地址都是独立代码块，鼠标移到块上点右上角复制按钮，只复制这一条。**

**直连（全量源）**

```
https://raw.githubusercontent.com/yangsc6/link-index-dist/refs/heads/main/source.json
```

**加速（全量源，国内推荐）**

```
https://raw.githubusercontent.com/yangsc6/link-index-dist/refs/heads/main/source-accel.json
```

在 SideStore / SideKite / AltStore 里填上面的地址即可订阅。直连不走代理拉不动时，用加速那条，或在地址前加你自己的加速前缀（如 `https://gh-proxy.com/`）。

## 说明

- IPA 安装包都不在本仓库：每个 App 的下载地址仍指向其上游 Releases，本仓库只承载索引与图标。
- 想加/删 App，用模块控制台的「加/删应用」或快捷指令，往私有上游的收件箱提交，构建完成后这里自动更新。
