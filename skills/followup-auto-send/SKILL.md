# 跟进邮件自动发送（Follow-up Auto Send）

- Tom 2026-11-24 下达的自动化工作流：凡是已经录入猎头空间、**有邮箱、且首封外联邮件已经发出**的人选，未回复的，由 Muse **自动**按节奏发跟进 #2、#3，不再等 Tom 逐批点名、不再逐封问他。
- 本 skill 只管「什么时候自动发、发给谁」的触发与调度；模板、串联方式、编码与核验纪律全部按 skill `followup-email-system` 执行，两者叠加适用。
- 长期生效；同步存于 GitHub 仓库 tomasshane20230813-bot/Tom-Xia-SKill- 的 skills/followup-auto-send/。

## 节奏（2026-11-24 定版：每隔 2 天；2026-11-26 Tom 改为按工作日算）

- **每隔 2 个工作日一封**：跟进 #2 = 首封发送日起算第 2 个工作日；跟进 #3 = 跟进 #2 发送日起算第 2 个工作日（即首封起算第 4 个工作日）。没有 #4。
- **工作日 = 周一至周五（北京时间），周六周日不算**：到期日落在周六或周日时，自动顺延到下一个工作日。到期日永远不会落在周末。
- **注意（2026-11-28 事故）**：到期日按工作日算只保证新到期日不落周末；已逾期未发的 backlog（到期日 ≤ 今天）在周末仍会被扫轮命中，当天周六就误发了 9 封。周末防护不能只靠到期日推算，必须靠扫轮本身周末不跑（见下）。
- 算例（自首封发送日起数，周末跳过）：
  - 首封周四 → #2 下周一（周五算第 1 个、周一算第 2 个），#3 下周三（周二第 1 个、周三第 2 个）。
  - 首封周五 → #2 下周二（周一第 1 个、周二第 2 个）。
  - 首封周三 → #2 周五（周四第 1 个、周五第 2 个）。
- 此节奏覆盖一切旧口径（followup-email-system 原 T+3/T+7、以及 2026-11-24 上午短暂用过的每 3 天）；已排期的按新规顺延为准。
- 已回复者一律不发（发送前必须查收件箱）；婉拒者走 decline 固定回复，不进本节奏。

## 自动调度

- cron `followup-auto-send-daily` 每周一至周五约 10:23（北京时间）扫一轮；周六周日不跑。扫轮起手先判今天是不是周末：是则直接静默退出，不读空间、不建稿、不发送、不汇报。
  1. 读猎头空间候选人（stage=contacted），结合人物档与 Gmail 已发送，算出每人的首封日、已发跟进数、下一封到期日。
- 已约电话的人不在本扫轮内：卡一改 replied（约上通话即改），跟进 #2/#3 全部停掉；本扫轮只读 stage=contacted 的卡，replied 的自动排除，不用逐个点名跳过（Tom 2026-12-04 再定）。
  2. 到期且无回信的，按 followup-email-system 构建 .eml（threaded 回首封、真实 Message-ID、Subject 含非 ASCII 时 RFC 2047、单独薪资带的人靠 Re: Subject 与首封一致自动沿用），逐封顺序发、间隔随机 3–7 分钟、逐封从已发送核验。
  3. 发完更新人物档与空间卡的 nextFollowUp（一行总账：谁、第几封、已核验）；#3 发完写明「跟进已完结，无 #4」。
  4. 有发送或有阻塞才向主聊天汇报；无人到期则静默。
- Tom 已明确说先不发、或已摆给他等他定而尚未回复的人选，一律跳过、不建稿、不发送，其 nextFollowUp 保持不动，等他一句话再动。
- 已建好的跟进稿若因审批过期未发，下次直接复用该稿发送，不重建、不改编号。
- 发送若被审批卡挡下：记成待审批清单汇报 Tom，绝不静默、绝不绕过。

## 批量预审批，一次审完（Tom 2026-11-30 定）

- 建好当天全部待发跟进稿之后、发第一封之前，一次性为当天每一封调用 permissions.preapprove（connector `gmail`，method `users.messages.send`，binding 含 `recipients`（该封全部 To/Cc/Bcc 地址）与 `thread_id`（首封 threadId）；每次调用最多 8 个 action，超过 8 封分两次调）。**绝不带 schedule_id**——定时任务的预审批一律 not_preapprovable（2026-12-01 实测），预审批只在 Tom 在场的前台轮次里做；新一轮次启动发送前重新做一次批量预审批。完整规则见长期 skill `followup-batch-approval`（Tom 2026-12-03 立为长期规则：所有批量跟进审批一律一次性汇总）。
- 然后停下等 Tom 在 Muse App 里一次点完（卡会一次性全到齐）；不要逐封现要现等、不要在扫轮中途再弹卡。
- 被 Tom 拒绝或过期未点的那封不发，记入待审批清单随总账汇报，不重试、不绕过、不换账号重发。
- 查 Gmail 只用 hatch_gws_cli（list/get），绝不调用连接器的搜索/读取工具，避免读操作也弹审批卡。（2026-12-02 修正：这句只适用于扫轮 worker 当轮内的调用；发送脚本作为独立后台进程运行时，hatch_gws_cli 的 Gmail 调用同样逐封弹卡，见下节。）
- 教训 2026-11-30：此前逐封现要现批，Tom 一上午被卡打断多次，当场发火；改成批量预审批后他一次点完、扫轮中途不再弹卡。审批提醒（whatsapp-approval-watch）也同步改成一轮一条汇总，不再一卡一提醒。

## 发前防重只读本地日志，绝不调 Gmail 搜索（2026-12-02 定）

- 批量发送脚本发每一封之前的"这封发出去了没"检查，只读脚本自己的日志文件（扫 `SENT-VERIFIED` 行，按 To 地址匹配），绝不调 Gmail 搜索/读取。
- 原因（2026-12-02 实测）：后台跑的发送脚本里每次 Gmail 搜索（`users messages list/get`，哪怕走 hatch_gws_cli）都会弹一张新审批卡，17 封就是 17 张；Tom 当晚出门在外一张张点，22:57 发火。发送本身不额外弹卡——批量预审批一次覆盖。改成读日志后，22:58 Kuan Wei Lee 那封 9 秒发出、零卡。
- 适用边界：扫轮 worker 自己在当轮里调 Gmail 查收件箱/已发送（核验回信、核对首封日）不受此限；禁的是发送脚本作为独立后台进程运行时再去查 Gmail。断点续跑用 `start_idx` 跳过已发序号；续跑前先人工核验日志尾行 + 已发送里查下一封收件人。
- 写新扫轮脚本时把这条写进脚本注释；详见长期 skill `followup-send-dedup-log-only`。

## 发送路径兜底：raw 与草稿双双报 prepare 失败时改走 +send（2026-12-04 定）

- 2026-12-04 下午 15:14 起实测：`users messages send --upload` 与 `users drafts send` 共用 prepare 步骤，双双报 `could not prepare send; no message was sent`，tomxiaoversea raw×4 + draft×5、thomasxia469 raw×2 + draft×1，12 次全部失败、已发送 0 封；连接 status 是 connected、scope `users.messages.send` 是 granted，不是账号/地址/内容问题。`+send` 快捷方式是另一条准备路径，一次即发，531/532/533 号首封均已核验 SENT。
- 兜底顺序（每封）：raw send 失败两次 → 草稿路径（drafts create + drafts send）→ 也失败 → 改走 `+send`：从该封 .eml 提取纯文本正文与解码后 Subject，`hatch_gws_cli gmail +send --to <收件人> --subject <解码后 Subject> --body <正文>`，body 用 python subprocess 传参避开 shell 引号坑；发件账号与首封同账号（默认 tomxiaoversea，thomasxia469 的加 `--account d86ba77556f44160a6671c71d091b50a`）。
- 代价与记录：`+send` 没有 threadId 参数，带不上 In-Reply-To/References，发出后落在新 thread（Gmail 常按 Re: Subject 归并，但不保证）；日志、人物档、空间卡必须写明「该封经 +send 发出、落在新 thread <新 threadId>」，后续跟进串这个新 thread，不再串原首封 thread。核验照常：已发送读回 To/Subject/正文（QP 序列为 0）。
- 换号修不好 prepare 失败（prepare 是连接器共享步骤），不要换号死磕；+send 同样走审批卡，不绕过。

## 数据来源与判定

- 「已发首封」以 Gmail 已发送为准，不凭记忆；「无回信」以发送前查该人邮箱的收件箱记录为准。
- 空间卡的 nextFollowUp 与人物档的跟进记录是排期依据；两者冲突时以 Gmail 实际发送记录为准并当场修正记录。
- 无邮箱的人选不进本流程（空间 stage=new 的多为此类），由 Tom 自行用 WhatsApp/LinkedIn 联系。

## Email Campaign 就是本扫轮（Tom 的叫法，不是另一套系统）

- Tom 说的「加入 Email Campaign」= 进入本自动发送：卡 stage=contacted + 有邮箱 + 首封已发。卡上写「已加入 Email Campaign」的人照常由本扫轮发跟进，绝不能以此为由跳过。
- 教训 2026-11-27：Bryan Ooi 的 #2 到期日 11-27 当天被扫轮跳过（误以为另有系统发），Gmail 核验他名下只有首封 358 号，#2 漏发。关卡（stage → closed）即停，无其他系统可停、无需 Tom 手动处理。

## 与其他规则的关系

- 新人选录入时卡上写准首封日与跟进到期日（见 candidate-intake-sync），本流程才有据可依。
- 发件账号（Tom 2026-11-26 21:21 定，纠正当日 21:16 的"一律走新邮箱"口径）：邮件活动现有两个发件账号——tomxiaoversea@gmail.com 与 thomasxia469@gmail.com。跟进 #2/#3 一律与首封同账号、串联首封 thread（首封从哪个账号发，跟进就从哪个账号发）；发前按该账号查收件箱与已发送核验。首封账号以 Gmail 已发送记录为准，不凭记忆；已发出的 thread 不换账号。
- Tom 当批另有指示（如某人先不发、某批作罢）时从其指示，并在记录里写明。
