# dsh-Go 客户端修复补丁（非官方）

针对 `ccch1mneyyy/dsh-Go` 1.7.0（base `0899603`）的客户端侧修复，按仓库政策「不收外部 PR」以补丁形式提供。全部改动只涉及 Flutter/Dart 客户端与文案/测试，不改主机协议、runtime、Android 原生代码。

## 补丁（按顺序 `git am` 或 `git apply`）

| 文件 | 对应 issue | 内容 |
|---|---|---|
| `patches/0001-team-roster-from-subagent-catalog.patch` | #1532 | `agentTeam` 只剩 `enabled/tasks` 后，团队「成员」改从 Lead 的 `subagentCatalog`（continuable 子代理）派生；头部团队胶囊与团队页入口按 `enabled` 判定，没开团队时回落子代理。 |
| `patches/0002-drawer-workspace-groups-time-companion-hide.patch` | #87 / #742 / #1310 / #595 / #2051 | 抽屉「全部对话」按工作区分组、可展开收起并记住折叠；切换工作区面板加搜索；会话行显示最近活动时间；`ui.json` 新增 `hide.companionRow`。 |
| `patches/0003-chat-immersive-reading-responsive-tables.patch` | #1570 / #2315 | 聊天页手指下读 120px 进入沉浸阅读（收顶栏/输入条/键盘），回拉 24px 或到顶还原；Markdown 表格 2–3 列弹性折行、4 列以上转卡片并可切回横表，消除横向滚动。 |

## 应用

```bash
git clone https://github.com/ccch1mneyyy/dsh-Go.git
cd dsh-Go
git checkout 0899603
git am /path/to/patches/0001-*.patch
git am /path/to/patches/0002-*.patch
git am /path/to/patches/0003-*.patch
(cd app && flutter pub get && flutter analyze)
```

## 验证（本机记录）

- `flutter analyze`：No issues found。
- `packages/dsh_client`：`dart analyze` 干净；`dart test` 2692 通过，唯一失败是 Windows 尾随空格文件名用例（与改动无关）。
- 客户端功能测试：drawer / workspace / ui_config / chat 相关用例按文件串行全过；golden 像素测试在 Windows 与 CI Linux 有渲染差异，未作为通过依据。
- 已用同一份代码编出 arm64 `.test` 并存包自测（不随此仓库发布 APK）。

## 说明

- 这些补丁不是官方发布，按 AGPL-3.0 提供；合并与取舍由维护者决定。
- 对应讨论见上游 issue：#1532、#87、#742、#1310、#595、#2051、#1570、#2315。
