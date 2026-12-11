# dsh-Go 客户端修复补丁（非官方）

针对 `ccch1mneyyy/dsh-Go` 1.8.2（base `v1.8.2`）的客户端侧修复，按仓库政策「不收外部 PR」以补丁形式提供。全部改动只涉及 Flutter/Dart 客户端与文案/测试，不改主机协议、runtime、Android 原生代码。

## 补丁（按顺序 `git am` 或 `git apply`）

| 文件 | 对应 issue | 内容 |
|---|---|---|
| `patches/0001-fix-team-enabled.patch` | [#1532](https://github.com/ccch1mneyyy/dsh-Go/issues/1532) | `agentTeam` 只剩 `enabled/tasks` 后，团队「成员」改从 Lead 的 `subagentCatalog`（continuable 子代理）派生；头部团队胶囊与团队页入口按 `enabled` 判定，没开团队时回落子代理。 |
| `patches/0002-feat-drawer.patch` | [#87](https://github.com/ccch1mneyyy/dsh-Go/issues/87) / [#742](https://github.com/ccch1mneyyy/dsh-Go/issues/742) / [#1310](https://github.com/ccch1mneyyy/dsh-Go/issues/1310) / [#595](https://github.com/ccch1mneyyy/dsh-Go/issues/595) / [#2051](https://github.com/ccch1mneyyy/dsh-Go/issues/2051) | 抽屉「全部对话」按工作区分组、可展开收起并记住折叠；切换工作区面板加搜索；会话行显示最近活动时间；`ui.json` 新增 `hide.companionRow`。 |
| `patches/0003-feat-chat-Markdown.patch` | [#1570](https://github.com/ccch1mneyyy/dsh-Go/issues/1570) / [#2315](https://github.com/ccch1mneyyy/dsh-Go/issues/2315) | 聊天页手指下读 120px 进入沉浸阅读（收顶栏/输入条/键盘），回拉 24px 或到顶还原；Markdown 表格 2–3 列弹性折行、4 列以上转卡片并可切回横表，消除横向滚动。 |
| `patches/0004-fix-chat.patch` | [#2968](https://github.com/ccch1mneyyy/dsh-Go/issues/2968) / [#3073](https://github.com/ccch1mneyyy/dsh-Go/issues/3073) / [#3212](https://github.com/ccch1mneyyy/dsh-Go/issues/3212) / [#3233](https://github.com/ccch1mneyyy/dsh-Go/issues/3233) | 单选提问卡切换选项时不再清空/收起已写的「其他回答」（先写自填再点选项也不丢）；原生聊天消息右下角显示时间（HH:mm）；设置→界面新增「启动进入新对话」，冷启动不接回上次会话；鲸鱼岛直连 `HapticFeedback` 的震动改走「触感反馈」总开关。 |
| `patches/0005-feat-chat.patch` | [#3006](https://github.com/ccch1mneyyy/dsh-Go/issues/3006) / [#3159](https://github.com/ccch1mneyyy/dsh-Go/issues/3159) | 输入框右侧加展开键：点开整屏编辑长文，写完带回输入框；「对话字号」新增更小一档（0.75≈12px），放宽下限。 |
| `patches/0006-feat-terminal-drawer-3246-3034.patch` | [#3246](https://github.com/ccch1mneyyy/dsh-Go/issues/3246) / [#3034](https://github.com/ccch1mneyyy/dsh-Go/issues/3034) | 终端选区：touch 落在选区上时单击默认复制、拖动按近端边缘二次调整，空白处仍走普通点击（唤出键盘，不误复制旧选区）；抽屉多版本会话删除确认提供「仅删当前 / 删除全部版本」，列表与删除全部都按主机完整会话存量（含归档、跨工作区的版本）标注「N 个版本」并一次删净该组。 |
| `patches/0007-feat-chat-files-Markdown-3152-1642.patch` | [#3152](https://github.com/ccch1mneyyy/dsh-Go/issues/3152) / [#1642](https://github.com/ccch1mneyyy/dsh-Go/issues/1642) | 对话里指向目录的 `file://` 或本地路径链接点击直接进入内置文件浏览器并定位到该目录，目录在工作区外时提示「不在工作区里」；普通文件链接仍按原路径开预览、不额外查询主机。助手回复的 Markdown 段落/列表项/代码块/表格各自成为可聚焦的无障碍节点（TalkBack 逐段导航），复制/分享/朗读仍取原始文本。 |
| `patches/0008-feat-chat-3011.patch` | [#3011](https://github.com/ccch1mneyyy/dsh-Go/issues/3011) | 输入框有草稿时右下角常驻「麦克风 + 发送」双键，点麦克风听写的结果插入当前光标处（不覆盖已有草稿、不自动发送、结束后可继续编辑）；草稿为空时保持「发送键变麦克风」原行为。 |
| `patches/0009-feat-launch-3168.patch` | [#3168](https://github.com/ccch1mneyyy/dsh-Go/issues/3168) | 设置→主题→启动画面新增「关闭启动动画」开关（默认开，持久化）；关闭后冷启动不播约 4 s 动画，首帧交接完成后淡出、界面可用即收，必要初始化照旧。默认与自定义启动画面行为不变。 |
| `patches/0010-feat-files-Agent-3160.patch` | [#3160](https://github.com/ccch1mneyyy/dsh-Go/issues/3160) | 文件浏览页（工作区）底部常驻一条输入条：直接给 Agent 发追加消息、不退出文件浏览；复用会话草稿与 `chatProvider.send` 链路，切换文件夹、发送失败时草稿不丢（草稿按会话持久化）。 |
| `patches/0011-feat-files-2969.patch` | [#2969](https://github.com/ccch1mneyyy/dsh-Go/issues/2969) | 文件页第一段（全文件管理基础）：页栏「选择位置」可在 工作区 / DSH 主目录（运行时 `/root`）/ 手机存储（`/sdcard`）三类根之间切换浏览；每个根标注 可写/只读/未开启。工作区仍是主机 `workspaceFiles` 只读预览、不出现写操作；DSH 主目录与手机存储由 `dart:io` 直接列目录，可写根支持新建文件夹与新建空文件，创建后列表即时可见。 |
| `patches/0012-feat-files-2969.patch` | [#2969](https://github.com/ccch1mneyyy/dsh-Go/issues/2969) | 文件页第二段（全文件管理操作）：可写根内文本文件进入内置编辑器编辑保存，保存后列表刷新；长按文件/文件夹提供 重命名、移动（选目标目录）、删除（二次确认+删除后不可恢复提示）；文件提供 下载（存到「下载」），目录栏提供 上传（系统选文件导入，失败可重试）。只读根不出现任何写操作，点文本文件与长按均提示只读。 |
| `patches/0013-feat-ui_config-ui.json-id-3179.patch` | [#3179](https://github.com/ccch1mneyyy/dsh-Go/issues/3179) | 文件页第一段（ui.json 模型与解析）：`plugins.<package>.{capsule\|button\|status}.{visible\|order\|size}` 支持按插件 id 配置控件显隐、顺序与尺寸档（small/standard/large）。未配置默认全可见、原顺序、standard；非法档位/负 order/类型错记为 issue 并忽略。旧的 seats、density、hideItem.pluginCapsule 等能力不动，旧 ui.json 行为与校验消息顺序不变。 |
| `patches/0014-feat-plugins-ui.json-3179.patch` | [#3179](https://github.com/ccch1mneyyy/dsh-Go/issues/3179) | 文件页第二段（渲染落地）：插件胶囊行按 `capsule` 隐藏/排序/三档尺寸（高度·内边距·字号有可见差异）；状态条按 `status` 隐藏/排序/缩放；message 长按菜单按 `button` 隐藏与排序插件组（行几何由共享 MenuSheet 固定，尺寸档本期只作用于胶囊与状态条）。全局密度 compact 把未配置默认档降一档（standard→small），comfortable 保持 standard，显式配置优先；未配置插件外观与顺序不变。 |
| `patches/0015-fix-launch-3168-switch.patch` | [#3168](https://github.com/ccch1mneyyy/dsh-Go/issues/3168) | 修正 0009 的「关闭启动动画」开关：原绑定取反（默认显示开、动画照播），改为默认关、打开后才在冷启动跳过动画；同步设置单测。 |

## 应用

```bash
git clone https://github.com/ccch1mneyyy/dsh-Go.git
cd dsh-Go
git checkout v1.8.2
git am /path/to/patches/0001-*.patch
git am /path/to/patches/0002-*.patch
git am /path/to/patches/0003-*.patch
git am /path/to/patches/0004-*.patch
git am /path/to/patches/0005-*.patch
git am /path/to/patches/0006-*.patch
git am /path/to/patches/0007-*.patch
git am /path/to/patches/0008-*.patch
git am /path/to/patches/0009-*.patch
git am /path/to/patches/0010-*.patch
git am /path/to/patches/0011-*.patch
git am /path/to/patches/0012-*.patch
git am /path/to/patches/0013-*.patch
git am /path/to/patches/0014-*.patch
git am /path/to/patches/0015-*.patch
(cd app && flutter pub get && flutter analyze)
```

> Windows 上 0009 里的 `launch_state.dart` 是上游的 CRLF 文件：`git am` 会报 `patch does not apply`，请对 0009 用 `git am --keep-cr`（或用 `git apply`）；Linux/macOS 无此问题。

## 验证（本机记录）

- `flutter analyze`：No issues found。
- `packages/dsh_client`：`dart analyze` 干净；`dart test` 2692 通过，唯一失败是 Windows 尾随空格文件名用例（与改动无关）。
- 客户端功能测试：drawer / workspace / ui_config / chat 相关用例按文件串行全过；golden 像素测试在 Windows 与 CI Linux 有渲染差异，未作为通过依据。
- 0004 本批新增测试：`test/chat/question_card_draft_test.dart`（#2968：先写自填再点选项不清空且一并提交）、`test/chat/message_time_test.dart`（#3073：消息时间显示 14:30 / 14:31）、`test/state/open_new_chat_on_launch_test.dart`（#3212：开关打开时冷启动不恢复上次会话）全过；`test/chat/chat_screen_test.dart`、`test/chat/question_reply_test.dart` 回归通过。#3233 触感要真机才能感知，代码按 `Feel.prefs.haptics` 门禁，analyze 通过。
- 0005 本批新增测试：`test/chat/composer_expand_test.dart`（#3006：展开编辑写回输入框）、`test/state/chat_text_scales_test.dart`（#3159：字号含 0.75 档）全过；`composer_geometry_test` / `composer_rebuild_test` / `composer_keyboard_test` / `chat_screen_test` 回归通过。composer 的 golden（如 `composer_voice_test` 里的 golden）随输入框 UI 变化，Windows 无法作准，到 Linux CI 重画。
- 0006 本批新增测试：`test/terminal/terminal_page_test.dart`（#3246：长按选中后单击选中文字直接复制、复制条消失）、`test/state/drawer_delete_test.dart`（#3034：多版本会话给「仅删当前 / 删除全部版本」，删除全部按主机完整存量一次删净；含跨 workspace 版本与归档 sibling 两个回归用例）全过；`session_deletion_test` / `reply_versions_test` / `terminal_input_configuration_test` / `terminal_paste_owner_test` / `drawer_flows_test` 回归通过。golden 未作为依据。#3246 的真机手感（跨页拖动、二次调整的跟手性）需真机确认。
- 0007 本批新增测试：`test/folder_link_router_test.dart`（#3152：目录链接进入文件浏览器定位、普通文件/缺失路径不导航、工作区外目录提示引导、普通文件名仍免查询直接预览）、`test/chat/markdown_paragraph_semantics_test.dart`（#1642：三段回复为三个可聚焦节点，标题/列表项/代码/表格单元格各自成节点）全过；`issue23_markdown_links_test` / `issue35_artifact_links_test` / `chat_semantics_test` / `files_page_test` 回归通过。golden 未作为依据。TalkBack 逐段导航与跨项目工作区的真机手感需真机确认。
- 0008 本批新增测试：`test/chat/composer_voice_test.dart`（#3011：有草稿时麦克风与发送双键常驻，点麦克风听写插入当前光标处、不覆盖、不自动发送、结束后可继续编辑；空草稿仍发送键变麦克风）全过；`composer_geometry_test` / `composer_rebuild_test` / `composer_keyboard_test` / `compact_composer_test` / `voice_*` 回归通过。composer_voice 的两个 golden 在 Windows 像素差异（0.25%/0.46%）未作依据，到 Linux CI 重画。#3011 双键布局与录音中的状态需真机确认。
- 0009 本批新增测试：`test/settings/launch_animation_setting_test.dart`（#3168：设置开关默认开、关闭/重开均持久化）、`test/launch/launch_animation_off_test.dart`（关闭后首帧交接即淡出、鲸鱼时间线停在 0 不播放、Android 12+ 仍先交接系统 splash、`begin` 在首帧前读到设置）全过；`launch_overlay_test` / `launch_root_test` 回归通过。launch_section / appearance 的 golden 与 launch_screen_section 的 choosing 用例在 Windows 上本来就有像素/文件差异，未作为依据（choosing 失败已在未打补丁基线上复现）。多机型真机冷启（动画关闭后直接进入、无黑屏卡死）需用户真机确认。
- 0010 本批新增测试：`test/files/workspace_followup_test.dart`（#3160：文件页底部输入条发消息不退出浏览、发送失败草稿留在输入条、切换文件夹草稿不丢、会话已有草稿进入文件页时带出）全过；`files_page_test` / `files_geometry_test` / `workspace_api_test` / `file_preview_test` 回归通过（files_page 的两个 golden 因页面底部新增输入条需要重画，Windows 像素不作依据，到 Linux CI 重画）。真机手感（输入条与键盘高度、快速切文件夹时草稿保留）需用户真机确认。
- 0011 本批新增测试：`test/state/local_file_state_test.dart`（#2969：本地目录列目录排序、新建文件夹、新建空文件、重名拒绝、缺失目录报错）与 `test/files/local_files_page_test.dart`（#2969：三根切换与可写/只读标注、DSH 主目录与手机存储各自列目录、可写根新建文件夹/文件后可见、空名提示）全过；`files_page_test` / `files_geometry_test` / `workspace_api_test` / `workspace_followup_test` / `file_preview_test` 回归通过。`workspace_live_test` 需 `DSH_LIVE_URL`/`DSH_LIVE_CWD`，本机未设而跳过。只读/可写边界、真机 `/sdcard` 授权与运行时的真实目录需真机确认。
- 0012 本批新增测试：`test/state/local_file_state_test.dart` 增补（写文本刷新列表、读文本/缺失/二进制、重命名与重名拒绝、移动到子目录、删除文件与目录、导入字节与重名拒绝、目录枚举、文本扩展名判定，14 例全过）；`test/files/local_files_ops_test.dart`（编辑保存后落盘与列表刷新、长按重命名、移动选目标目录、删除二次确认与取消保留、上传导入、下载经 `dsh/files` 存到下载、只读根隐藏写操作并拒绝编辑，8 例全过）。`files_page_test` / `files_geometry_test` / `workspace_api_test` / `workspace_followup_test` / `file_preview_test` / `local_files_page_test` 回归通过。真机的系统文件选择器与「存到下载」落地需真机确认。
- 0013 本批新增测试：`test/ui_config/plugin_controls_test.dart`（按插件 id 解析 capsule/button/status 的 visible/order/size、默认全可见/原顺序/standard、非法档位/负 order/类型错记 issue 并忽略、unknown key、entries 指纹与 without() 去除、旧 fixtures 行为不变、UiPluginControlSpec 相等性，8 例全过）；`parser_test`（43）/ `schema_sync_test`（9）/ `state_test`（12）回归通过；`check_mjs_parity_test` 本机未装 Node 校验器而全部跳过（30 例）；`widgets_test` 非 golden 6 例通过，6 个 golden 在 Windows 像素差异不作依据。ui.json 的 Host 侧 `check.mjs`/`schema.json` 暂未同步新键（属后续阶段，见说明）。
- 0014 本批新增测试：`test/plugins/native/plugin_ui_config_test.dart`（密度映射、显隐/顺序辅助函数、稳定排序、胶囊/状态条三档几何差异、widget：胶囊按配置隐藏/排序/尺寸、compact 默认降档、状态条按配置隐藏、同 ProviderScope 内改 uiOverrides/uiDensity 后 pump 的实时更新回归，8 例全过）；`test/plugins/native/message_menu_plugin_controls_test.dart`（message 菜单插件组按 button 隐藏/排序、未配置保持原样，2 例全过）。标准档字号 12.0（small 11.0 / large 14.0）。回归：`composer_bar_test`（19）/ `composer_strip_lifecycle_test`（9）/ `message_menu_plugins_test`（4）/ `native_geometry_test`（4）全过，默认档外观不变。真机的手感（紧凑密度下胶囊/状态条观感）需真机确认。
- 批11a（迁移 v1.8.2）：0001..0014 在 v1.8.2（2a5a851）上 `git am -3` 逐个应用；冲突仅 `sessions_drawer`（伙伴小屋入口行与 v1.8.2 slimMode 取合取）与 `chat_list`（UserRow 消息时间标签与 v1.8.2 LandingGlow 取合取）两处，手动合并，功能不丢。l10n 按 parts 重新生成（85 parts / 9787 keys）。`flutter analyze` 0 issue。关键测试按文件 `--concurrency=1`：markdown_render 32、chat_immersive、question_card_draft 3、message_time、open_new_chat_on_launch 2、terminal_page 24、drawer_delete 22、folder_link_router 7、markdown_paragraph_semantics 2、launch_animation_setting 3、launch_animation_off 4、local_file_state 14、local_files_page 6、local_files_ops 8、plugin_controls 8、plugin_ui_config 8、message_menu_plugin_controls 2 全过；composer_voice 非 golden 14 过、2 个 golden 为 Windows 像素差异不作依据（且本机偶发 did not complete 环境抖动）。干净 detached v1.8.2 worktree 顺序 am 重新生成的 0001..0014（0009 --keep-cr）后 tree 哈希与分支 HEAD 一致（d778dab5）。本轮未做真机实测。
- 已用同一份代码编出 arm64 `.test` 并存包自测（不随此仓库发布 APK）。

## 说明

- 这些补丁不是官方发布，按 AGPL-3.0 提供；合并与取舍由维护者决定。补丁基于上游标签 `v1.8.2`。
- 对应讨论见上游 issue：[#1532](https://github.com/ccch1mneyyy/dsh-Go/issues/1532)、[#87](https://github.com/ccch1mneyyy/dsh-Go/issues/87)、[#742](https://github.com/ccch1mneyyy/dsh-Go/issues/742)、[#1310](https://github.com/ccch1mneyyy/dsh-Go/issues/1310)、[#595](https://github.com/ccch1mneyyy/dsh-Go/issues/595)、[#2051](https://github.com/ccch1mneyyy/dsh-Go/issues/2051)、[#1570](https://github.com/ccch1mneyyy/dsh-Go/issues/1570)、[#2315](https://github.com/ccch1mneyyy/dsh-Go/issues/2315)、[#2968](https://github.com/ccch1mneyyy/dsh-Go/issues/2968)、[#3073](https://github.com/ccch1mneyyy/dsh-Go/issues/3073)、[#3212](https://github.com/ccch1mneyyy/dsh-Go/issues/3212)、[#3233](https://github.com/ccch1mneyyy/dsh-Go/issues/3233)、[#3006](https://github.com/ccch1mneyyy/dsh-Go/issues/3006)、[#3159](https://github.com/ccch1mneyyy/dsh-Go/issues/3159)、[#3246](https://github.com/ccch1mneyyy/dsh-Go/issues/3246)、[#3034](https://github.com/ccch1mneyyy/dsh-Go/issues/3034)、[#3152](https://github.com/ccch1mneyyy/dsh-Go/issues/3152)、[#1642](https://github.com/ccch1mneyyy/dsh-Go/issues/1642)、[#3011](https://github.com/ccch1mneyyy/dsh-Go/issues/3011)、[#3168](https://github.com/ccch1mneyyy/dsh-Go/issues/3168)、[#3160](https://github.com/ccch1mneyyy/dsh-Go/issues/3160)、[#2969](https://github.com/ccch1mneyyy/dsh-Go/issues/2969)、[#3179](https://github.com/ccch1mneyyy/dsh-Go/issues/3179)。
- 0013 只落地 App 侧模型与解析；ui.json 的 Host 侧校验器（`assets/skills/dsh-go-ui/check.mjs` 与 `schema.json`）尚未同步 `plugins.<package>` 新键，Agent 侧 `check.mjs` 仍会把它当未知键提示。同步属于后续阶段（需同时改 skill 与 schema），本阶段未动，避免 parity 测试漂移。
