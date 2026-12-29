# 我的车机源

Homebrew 可添加的静态软件源，使用 GitHub 公共仓库 + gh-proxy 发布。

## 车机添加地址

```text
https://gh-proxy.org/https://raw.githubusercontent.com/j9c4db4789-bit/sensus-apps/main/spappstore.json
```

## 源内可直接安装的应用

| 应用 | 版本 | 索引包 |
|---|---|---|
| CarPlay Plus | v20 | `carplayPLUS_v20_store.zip` |

## Homebrew 1.6.3-zh 说明

Homebrew 自身就是商店（PackageID `0x000000C1`）。按 Homebrew 的规则，其他仓库索引里的商店本体会显示为 “This is the Store itself”，不能从第三方源安装或更新；只能用 U 盘 VBF 或它固定的官方更新源。

因此以下文件已上传到仓库根目录，供直接下载后用 U 盘安装，不列入 `spappstore.json`：

- `Homebrew_CN_v1.6.3-zh_AA.vbf`
- `Homebrew_CN_v1.6.3-zh_TA.vbf`
- `Homebrew_CN_v1.6.3-zh_TB.vbf`

## CarPlay Plus v20 备用 VBF

`carplayPLUS_v20_AB_APP.vbf` 也已上传到根目录，供 U 盘安装；源索引里使用的是 zip 包，两者应用内容相同。

## 更新规则

- `versionCode` 必须等于包内 `ManifestFile.ini` 的 `ApplicationVersion`
- `url`、`size`、`sha256` 必须与实际文件一致
- 新版本上传后，车机 Homebrew 刷新仓库即可看到
