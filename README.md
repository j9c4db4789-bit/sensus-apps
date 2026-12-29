# 我的车机源（仅自用！）

这是一个 Homebrew 可添加的静态软件源。仓库结构：

```
spappstore.json                     # 索引
packages/<PackageID>-<版本>.vbf     # 应用包
```

## 发布到网上

任选一个公开、HTTPS、无需登录、能直接访问的静态托管：

1. **GitHub 公共仓库 + gh-proxy（国内最简单）**
   - 新建公开仓库，把本目录里的文件全部上传到根目录
   - 车机 Homebrew → 仓库 → 添加仓库，填：
     `https://gh-proxy.org/https://raw.githubusercontent.com/你的用户名/仓库名/main/spappstore.json`
2. **GitHub 公共仓库（直连）**
   - 车机添加：`你的用户名/仓库名`
3. **Gitee 等国内代码托管**
   - 上传到公开仓库，添加完整 raw HTTPS 地址，需实车验证 raw 直链是否能被车机访问
4. **对象存储 / 自有服务器**
   - 确保 `https://你的域名/路径/spappstore.json` 可直接打开
   - 车机添加这个完整地址

## 发布新版本

1. 替换或新增 `packages/` 里的包文件
2. 修改 `spappstore.json`：
   - `version`：展示版本号
   - `versionCode`：必须等于包内 `ManifestFile.ini` 的 `ApplicationVersion`，且比旧版大
   - `url`、`size`、`sha256`：与实际文件一致
3. 上传更新
4. 车机 Homebrew 刷新仓库即可看到更新

注意：`url` 可以是相对路径，也可以是完整 HTTPS 地址；Homebrew 不支持 `http://`、私有仓库、需要登录的地址和自签名证书。
