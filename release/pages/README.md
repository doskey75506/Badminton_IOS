# GitHub Pages · Badminton iPad

Public support and privacy pages for the iPad app `com.badminton.club`.
Developer: **Mobile Soft**. Support: **shenok.smth@gmail.com**.

## URLs

| App Store Connect field | English URL | Simplified Chinese URL |
| --- | --- | --- |
| Support URL | https://doskey75506.github.io/Badminton_IOS/ | https://doskey75506.github.io/Badminton_IOS/index.zh-Hans.html |
| Privacy Policy URL | https://doskey75506.github.io/Badminton_IOS/privacy.html | https://doskey75506.github.io/Badminton_IOS/privacy.zh-Hans.html |

## Publish / 发布

In the existing `doskey75506/Badminton_IOS` repository, use **Settings → Pages → Deploy from a branch → main → /docs**. Push the `docs/` files to `main`, then verify that the Pages deployment completes and each URL returns HTTP 200. These are plain HTML/CSS pages; no build dependency, scripts, remote fonts or analytics are required. `.nojekyll` bypasses Jekyll processing.

在既有仓库设置中选择 **Pages → Deploy from a branch → main → /docs**。将 `docs/` 文件推送至 `main`，等待部署完成，再确认以上地址均返回 HTTP 200。这些页面是静态 HTML/CSS，无构建依赖、脚本、外部字体或统计服务。

## Content basis / 内容依据

- `Sources/BadmintonKit/Models.swift` and `Storage.swift`: locally stored club/member/attendance/match records; deleting a member preserves historical match snapshots; ZIP export is not password-protected or encrypted by the app; import replaces all club data.
- `App/Badminton/AppState.swift`, `DataSyncPage.swift` and `Package.swift`: local language preference, system document pickers and no network or third-party analytics dependency.
- Both support pages reflect the iPad attendance queue, manual free-pick doubles, optional scores and void in Adjust.
- The privacy policy distinguishes local app processing from user-selected file providers, OS backups/diagnostics, Gmail support correspondence and GitHub website hosting.
- Contact details follow this developer's existing page-agent defaults, documented in the sibling AutoIDPhoto project.

以上内容以当前 App 实现为依据。支持页与隐私页均提供独立中英文版本；隐私政策区分本机记录、用户选择的文件提供商、系统备份、支持邮件与 GitHub 网站托管。未来变更数据处理方式时，请同步更新两种语言及日期。

No account-deletion webpage is needed: the app has no accounts. Both privacy pages explain local deletion, retained match history and separately stored backups.

App 无账号，因此无需账号注销页面。两种语言的隐私页均说明本机删除、历史比赛保留姓名，以及另存备份须单独删除。
