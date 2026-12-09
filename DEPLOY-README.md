# GitHub Pages 部署与发布前核对（审阅草稿）

拟发布者：XIAOHUA PENG；插件标识 interactive-script-evaluator-public；业务版本 1.2.0。

## 1. 先完善政策，再公开部署
- 已确认：个人发布、全支持地区、无额外插件费、GitHub Pages、最小化支持反馈、不主动收集完整剧本、不设置开发者遥测。
- 尚需确认：OpenAI 验证身份、真实公开支持/隐私邮箱及邮件服务商、支持记录保留及删除机制、备份与例外、用户请求处理方式、政策生效日期、报告使用权及条款责任安排、评价标准公开授权。
- 2026-12-09 复核：公开支持及隐私邮箱仍待确认，支持记录保留政策暂未确定；不选择30天或90天规则，不启用支持渠道，不公布虚构邮箱，不作固定删除或响应时限承诺。其余既有发布配置不变。
- 当前页面有草稿提示和 noindex。noindex 不是访问控制；不要把尚未审定的政策作为正式公开页面发布。正式生效后移除草稿提示与 noindex，补齐全部待确认字段，保持中文及英文内容一致。不得将待确认字段当成实际法律承诺。

## 2. 部署静态站点
1. 登录本人 GitHub 账户，创建独立公开仓库，建议名称 `interactive-script-evaluator`（实际名称由本人选择）。不要将内部评价标准、用户剧本、插件测试数据、密钥或其他私密文件上传到该公开仓库。
2. 将解压后的 `index.html`、`support.html`、`privacy.html`、`terms.html`、`style.css`、`assets/`、`.nojekyll` 上传到 `main` 分支根目录。此部署说明不必上传。须先完成第1节核对。
3. 在仓库 Settings → Pages 中选择 Build and deployment → Source: Deploy from a branch；Branch: main、/(root)，保存。
4. GitHub 显示部署完成后，从 Pages 设置复制实际站点地址并确认 HTTPS。无需自定义域名。GitHub 可能对访问者 IP 地址记录安全日志，与开发者遥测不同。
5. 使用未登录浏览器检查四页、支持渠道、链接、图标及内容。检查所有占位或待确认字段是否清理。

## 3. 填入插件发布清单
项目站点地址形式为 `https://<GitHub用户名>.github.io/<仓库名>/`（**仅示例，不是真实网址**）。实际地址必须来自部署结果；填写 `extensions.com.openai.interface` 中以下字段：

| 字段 | 对应真实站点页面 |
|---|---|
| websiteURL | index.html |
| supportURL | support.html |
| privacyPolicyURL | privacy.html |
| termsOfServiceURL | terms.html |

当前 ZIP 不写入任何虚构域名。获得实际 URL 后需验证可公开访问、内容正确且联系方式可用，再重新打包并校验；个人身份验证及平台扫描、声明、审核由授权发布者完成。Skills-only 无 MCP 视频或测试账号要求；公开隐私政策仍须完成。

官方参考：
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
- https://developers.openai.com/plugins/deploy/submission
- https://developers.openai.com/plugins/plugin-guidelines
