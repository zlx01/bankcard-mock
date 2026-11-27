# 银行卡号生成器

在浏览器中离线生成用于表单开发和格式校验的模拟银行卡号。页面使用内置的银行识别码（BIN）样本生成号码，并按 Luhn 算法计算校验位。生成结果只保存在当前页面内存中，仅供测试使用。

## 使用

用浏览器打开 `index.html` 即可使用，无需安装依赖。也可以访问 [GitHub Pages 部署地址](https://zlx01.github.io/bankcard-mock/)。

1. 页面默认生成 8 个借记卡号。切换到「信用卡」会自动生成 8 个信用卡号。
2. 点击「生成 8 个号码」可换一批，每条结果都显示样本对应的银行和卡片类型。
3. 点击单行复制按钮可复制纯数字卡号。「复制全部」会按行复制记录，每行的卡号和银行信息以制表符分隔，方便粘贴到表格。

## 部署到 GitHub Pages

1. 在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中，将 **Source** 设为 **GitHub Actions**。
2. 将 `index.html` 和 [部署工作流](.github/workflows/pages.yml) 推送到仓库默认分支。之后每次推送到默认分支都会自动发布。
3. 在 **Actions → Deploy to GitHub Pages** 查看运行结果。部署成功后，打开 `github-pages` 环境中的站点链接。需要重新部署时，可在同一页面点击 **Run workflow** 并选择默认分支。

## 数据来源

页面使用的 BIN 样本来自 MIT 许可的上游项目，版权与许可文本保留在 `index.html` 中。[0genlab/bankcard-validator](https://github.com/0genlab/bankcard-validator)
