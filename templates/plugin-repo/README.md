# 插件仓库发布模板

把以下文件复制到插件仓库：

- `.github/workflows/release.yml`
- `scripts/build-market-entry.mjs`

插件仓库根目录需要：

```text
plugin.json
host/ 或 client/
.github/workflows/release.yml
scripts/build-market-entry.mjs
```

发布：

```bash
git tag v1.0.0
git push origin v1.0.0
```

Release 资产：

```text
plugin-1.0.0.tgz
plugin-1.0.0.tgz.sha256
market-entry.json
```

可选：在插件仓库配置 `MARKET_REPO=owner/fabbox-market` 和 `MARKET_DISPATCH_TOKEN`，Release 后立即通知市场聚合。
