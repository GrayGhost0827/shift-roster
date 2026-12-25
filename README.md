# 班表 ShiftCal

> 倒班族的排班日历：循环排班一键排，今日班次一眼看，夜班津贴算得清。

周五晚上九点，上四班三运转的护士小林又在翻群消息：下周到底是早班还是夜班？同事临时换班后，纸质班表改了没？这个月上了几个夜班、夜班津贴该有多少？现在她只需在「班表」里选一次班制，整月班表自动排好；换班只改那一天，统计和 Excel 自动跟着变。

![班表首页：今日夜班、实时状态、本月指标与接下来 7 天](screenshots/01-home.png)

`Android 8.0+` · `离线可用` · `不申请网络权限` · `零第三方依赖` · `APK 约 91 KB` · `大字模式 1.2×` · `v1.0`

---

## 一眼看懂

### 原来有多麻烦

- **班制绕、靠脑记**：四班三运转 8 天一轮、做二休二 4 天一轮，排到第几轮、下周三是什么班，得掰手指算；一换起始日，整张表都要重推。
- **换班像打补丁**：同事临时换班、顶班、请假，记在微信里或改在纸上，最后自己也说不清哪天才改过，容易记错。
- **夜班津贴算不清**：夜班 80 元/次、这个月上了几次、周末上了几天班、总工时多少，月底靠回忆对账，导出表格还要手动排版。
- **排完就忘**：今晚 20:00 的夜班，下午一忙就忘了提前出门；其实只想有人提前 30 分钟提醒一句。

### 它怎么解决

1. **选一套班制，整月自动排** → 四班三运转、三班轮转、做二休二、做一休一、长白班五套预设，也能自定义 1–28 天周期和起始日。
2. **点一下日期，改班只改那一天** → 换班、加班、请假、改休都只是“覆盖这一天”；保存前实时显示和上一班的休息间隔，不足 11 小时会提醒。
3. **今日状态、月度统计、Excel 一起给** → 首页看“距上班还有多久 / 在班中 / 已下班”；统计看工时、夜班次数、津贴；一键导出两个工作表的 xlsx。

### 界面一览

| 画面 | 说明 |
| --- | --- |
| ![首页](screenshots/01-home.png) | 首页：今日班次与实时状态、本月出勤环、4 个指标卡、「接下来 7 天」列表。 |
| ![月历](screenshots/02-calendar.png) | 月历：班次色块、今天描边、换班/加班/请假小圆点；右侧是今日摘要与本月小计。 |
| ![今日详情](screenshots/03-day-sheet.png) | 今日详情弹层：班次、时长、津贴、与上一班/下一班的休息间隔，可直接进入改班。 |
| ![统计](screenshots/04-stats.png) | 统计：本月出勤、总工时、夜班次数、夜班津贴、周末上班、班次分布与近 6 个月工时。 |
| ![设置](screenshots/05-settings.png) | 设置：班制模板、周期预览、起始日期与起点、班次类型、上班提醒、大字模式与数据备份。 |

> 5 张截图均来自真机（Yan's Pad 横屏 2880×1800），示例数据全部相对“今天”生成：今天夜班、明天夜班、后天休息、大后天休息，并带 3 条换班/加班/请假示例。

### 30 秒上手

1. 安装 APK → 打开。首次是空状态：点「使用默认四班三运转」直接开始，或「从空白开始」去设置页挑模板；也可以点「载入示例数据看看」先逛一圈（已有数据时会先确认并覆盖，建议先导出备份）。
2. 到「设置 → 排班规则」：选班制、设起始日期、选“从周期第几天开始”。改完立即生效，首页、月历、统计一起刷新。
3. 回「首页」看今天什么班、还有多久上班；在「月历」点任意日期查看详情，点「改班」换成早/中/夜/加班/请假/休息，备注最多 60 字，保存后可随时「恢复默认」。
4. 到「统计」核对本月工时和夜班津贴，点「导出本月排班表 (xlsx)」保存到下载/文档；到「设置」打开上班提醒、切换大字模式，或导出/恢复 JSON 备份。

### 功能清单

- **循环排班引擎**：5 套预设 + 自定义 1–28 步；起始日期与起点可改；支持日期早于起始日、跨月、跨年；改班覆盖优先于周期，可一键恢复。
- **今日首页**：今日班次、时间、时长、津贴；实时状态覆盖未开始、在班中、已下班、休息、请假，以及 00:00–08:00 的“昨夜夜班进行中”；本月出勤环与 4 个指标卡。
- **月历与改班**：7 列月历（周一至周日），今天描边，覆盖日右上角有橙色小圆点，改后的班次直接显示在色块上（如「加」「请」）；改班弹层实时预览休息间隔，不足 11 小时给出橙色警告但仍可保存。
- **统计与导出**：出勤天数、总工时、夜班次数、夜班津贴、周末上班、加班/请假/休息天数、班次分布、近 6 个月工时；导出含「排班明细」「月度汇总」两个工作表，首行冻结、金额带 `¥` 格式。
- **上班提醒**：本地通知，提前 30 分钟；每次自动预约未来 7 天，休息/请假不提醒；不申请精确闹钟权限，不联网、无推送。
- **数据与隐私**：数据只存本机 `files/shiftroster.json`，不申请 INTERNET、不申请存储权限；备份/导出走系统文件选择器（SAF）；支持 JSON 备份、恢复、清空与关于。
- **显示与适配**：大字模式 1.2×（保留当前页）；横屏平板两栏/多列、手机竖屏单列；原生 View 手写界面，无 XML layout、无 AndroidX/Material。

### 下载安装

- 下载 [`releases/ShiftCal-v1.0.apk`](releases/ShiftCal-v1.0.apk)（约 91 KB / 90,667 字节，Android 8.0+，minSdk 26 / targetSdk 34）。
- 发布签名：release 证书 `CN=GrayGhost Portfolio`（RSA 4096，SHA-256 `0805ae3e75bdb62452253a5537e5527425fed13a42b0b770a80ba95f996e863c`）；校验方式与证书详情见 [`docs/测试报告.md`](docs/测试报告.md)。
- 镜像：[AtomGit · GrayGhost/shift-roster](https://atomgit.com/GrayGhost/shift-roster)（GitHub 为主仓库，内容同步更新）。
- 文件管理器点开安装；首次需允许「安装未知应用」。新版本直接覆盖安装，数据保留；卸载会清空本地数据，请先备份。
- 完整步骤、各页说明与换机流程见 [`docs/使用说明.md`](docs/使用说明.md)；测试证据见 [`docs/测试报告.md`](docs/测试报告.md)。
- 本仓库是作品集项目：公开可安装 APK、截图与技术文档，**不包含完整源码**；关键实现以真实代码片段形式放在 [`docs/技术实现.md`](docs/技术实现.md)。

---

## 技术实现

> 这一层写给工程师和面试官：为什么这样选、数据怎么存、核心算法有哪些边界、怎么验证。

### 技术选型与约束

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 语言 / UI | 纯 Java 8 + 原生 View，无 XML layout | 不引入 AndroidX/Material，界面全在 `MainActivity` 里按断点拼装，行为可控、包体小 |
| 依赖 | 零第三方依赖，APK 仅 90,667 字节 | 只用 `android.jar` + JDK；xlsx、日期、UI 小件都自己实现 |
| 存储 | 本机 JSON（`files/shiftroster.json`），原子写 + `.bak` 回退 | 单用户、数据量小；无数据库、无迁移成本；`allowBackup=false` |
| 权限 | 仅 `POST_NOTIFICATIONS`；无 INTERNET、无存储权限 | 提醒才需要通知；文件读写全部走 SAF，数据不出本机 |
| 构建 | `aapt2 → javac → d8 → apksigner`，脚本可复现 | 不依赖 Gradle；v2/v3 签名通过校验 |
| 测试 | 纯 JVM 单测 29 个（只编译 `core` + `test`，零 Android 依赖）+ 真机 5 页冒烟 | 算法边界在 JVM 里跑得快；真机只验证安装与页面 |
| 适配 | 断点 760dp；内容最大宽 1040dp；底部 4 tab 高 70dp | 横屏平板 2880×1800 为视觉主目标，手机竖屏单列不破版 |

### 架构

```
MainActivity（4 tab：首页 / 月历 / 统计 / 设置；render() 统一重绘；入口 demo/tab/sheet）
 ├─ 弹层：今日详情 openDaySheet / 改班 openOverrideSheet / 自定义周期 / 班次编辑
 ├─ data/RosterStore ── JSON 编解码、自愈读取、备份校验
 │     └─ kit.data.JsonFile（原子写 + .bak） · kit.data.Saf（导出/导入）
 ├─ core/（纯 Java，JVM 直测）RosterEngine · ShiftTypes · RestGap · MonthStats
 │     LiveStatus · ReminderPlanner · ExportBuilder · RosterState · CycleTemplates · TimeText
 │     └─ kit.core.Dates / Money / Xlsx（手写 OOXML）
 └─ 提醒：ReminderPlanner → kit.data.Notify（AlarmManager 非精确 + ReminderReceiver）
```

`core/` 不 import `android.*` 也不依赖 `org.json`，所以测试不需要模拟器；`data/` 是唯一碰 JSON 的层，读取时“自愈”；`ui/` 只有 `FlowLayout` 等少量自定义件，其余复用 `kit.ui.Ui / Sheet / RingView`；`kit/` 是共享工具箱（JsonFile / Saf / Notify / Xlsx / Dates / Money）。

### 数据模型

```json
{
  "app": "shift-roster", "version": 1, "exportedAt": "2026-12-24T23:34:00+08:00",
  "configured": true, "templateId": "four",
  "steps": ["early", "early", "mid", "mid", "night", "night", "rest", "rest"],
  "customSteps": [], "startDate": "2026-12-20", "startIndex": 0, "remindEnabled": true,
  "shiftTypes": [
    {"id": "early", "name": "早班", "startMin": 480, "endMin": 960, "color": "#F2B84B", "night": false, "allowanceCents": 0, "builtin": true},
    {"id": "mid", "name": "中班", "startMin": 960, "endMin": 1440, "color": "#4A7BD0", "night": false, "allowanceCents": 0, "builtin": true},
    {"id": "night", "name": "夜班", "startMin": 1200, "endMin": 480, "color": "#6C5CE7", "night": true, "allowanceCents": 8000, "builtin": true},
    {"id": "overtime", "name": "加班", "startMin": 480, "endMin": 1200, "color": "#E86A4A", "night": false, "allowanceCents": 0, "builtin": true},
    {"id": "leave", "name": "请假", "startMin": 0, "endMin": 0, "color": "#2E9E6B", "night": false, "allowanceCents": 0, "builtin": true}
  ],
  "overrides": [
    {"date": "2026-12-22", "shiftId": "night", "note": "和同事换班"}, {"date": "2026-12-28", "shiftId": "overtime", "note": "顶班"},
    {"date": "2026-12-30", "shiftId": "leave", "note": "家里有事"}
  ]
}
```

> 字段与真实导出/备份完全一致；上面是示例数据在真机截图那天（2026-12-24）的结构，实际示例每次按 `LocalDate.now()` 相对生成。

- 时间用“当天 0 点起的分钟数”：`startMin ∈ [0,1439]`，`endMin ∈ [0,1440]`；金额用“分”（夜班 8000 = 80 元）。
- `overrides` 只保存 `date + shiftId + note`，不存班次快照；所以修改班次定义后，历史日期按当前定义重算工时与津贴（详见技术文档的取舍）。
- 备份与本机文件同一格式，额外带 `app` / `version` / `exportedAt` 用于校验；`rest` 是周期里的休息标记，不在 `shiftTypes` 里。

### 核心算法

**循环排班（floorMod）**：日期 `d` 的周期下标 = `floorMod(daysBetween(startDate, d) + startIndex, len)`。Java 的 `%` 对负数返回负值，因此先 `r = a % m; if (r < 0) r += m`，保证日期早于起始日、跨月、跨年时仍落在 `[0, len)`。预设模板 5 套；自定义 1–28 步；`startIndex` 越界读取时归一化。选择“周期 + 覆盖”而不是逐日存班表：改模板或起始日只需改一个参数，整月即时重排；代价是历史只能按当前规则回算。

**跨天班次**：`endMin <= startMin` 视为跨天（夜班 20:00–08:00）；工时 = `(end - start + 1440) % 1440`，结果为 0 记 24 小时（UI 禁止普通班次开始=结束）；跨天班次归属**开始日**，结束时间在次日。中班 16:00–24:00 用 `endMin=1440` 表达，不算跨天。实时状态在 00:00–08:00 优先检查“昨夜的跨天班是否仍在进行”。

**11 小时休息间隔**：与前一日比较，`prevEnd = prev.endMin + (prev.crossesDay() ? 1440 : 0)`，`gap = 1440 + curr.startMin - prevEnd`。`gap < 660` 即冲突（恰好 660 分钟 = 11 小时不算冲突；负数表示时间重叠，也冲突）。前/当日为休息或请假时不比较；跨月/跨年按绝对日期取前一日。改班弹层实时预览；冲突只警告、不阻止保存。

**覆盖优先级**：`override（且 shiftId 有效） > 周期默认`；覆盖可把休息日改成加班、把工作日改成请假；删除覆盖即恢复周期；未知班次 id 的覆盖自动回退周期并清除标记。首页/月历/统计/导出/提醒全部走同一个 `RosterEngine.dayOn`，不存在多套口径。

**统计口径**（含未来日期，文案称“本月排班”）：出勤 = 非休息、非请假（加班算出勤并单独计加班次数）；总工时只累加出勤；夜班次数 = 出勤且 `night=true`；夜班津贴 = 出勤班次 `allowanceCents` 之和（默认仅夜班 80 元/次，自定义班次带津贴也累计）；周末上班 = 周六/周日且出勤；班次分布按“班次定义顺序 + 休息”输出，合计等于当月天数。

### 工程细节

- **数据不丢**：`JsonFile` 原子写 + `.bak` 回退；读取失败回退空状态而不是崩溃；保存失败给 toast；`allowBackup=false` 避免系统云备份把排班带走。
- **自愈读取**：内置班次缺失自动补齐；未知步骤/覆盖被丢弃；预设模板步骤以预设为准；自定义步骤为空回落四班三运转；`startIndex` 取正模；备注截断 60 字；自定义班次上限 24 个。
- **备份与导出**：全部走 SAF（`ACTION_CREATE_DOCUMENT` / `OPEN_DOCUMENT`），不申请存储权限；恢复前校验 `app/version/必需字段`，不合法给出中文原因；确认覆盖后才替换数据。
- **xlsx**：`kit.core.Xlsx` 手写 OOXML，`ExportBuilder` 生成「排班明细」（表头 + 当月每天，首行冻结）与「月度汇总」（合计、班次分布、生成日期）；金额用 `¥#,##0.00`，工时用数值小时；已用 openpyxl 二次校验。
- **提醒**：未来 7 天、提前 30 分钟、id `10000+offset`；重排前先取消 `10000..10006`；休息/请假/已过时间跳过；`remindMinute` 可为负（00:10 上班 → 前一天 23:40）；权限只在设置页/测试提醒时请求，不在启动时弹窗。
- **大字与适配**：`Ui.setFontScale(1.0/1.2) + recreate()` 并带回 `tab` 保留当前页；`Ui.wide()` ≥760dp 时首页 4 列指标、月历右栏 300dp、设置两栏，窄屏单列堆叠。
- **校验与边界**：班次名 ≤8 字、时段不能相同、津贴 0–100 万元、备注 ≤60 字、周期 1–28 步；删除自定义班次前检查周期/覆盖引用；非法月份返回空统计；任何未知班次 id 回落休息。

### 测试

- **JVM 单测 29 个全部通过**（`29 passed, 0 failed`）：floorMod、负 diff、跨月/跨年、自定义周期、跨天工时、覆盖优先级、11h 边界、统计与津贴、xlsx 结构与行数、实时状态、提醒计划、示例数据、班次编辑、28 步周期等。见 [`docs/测试报告.md`](docs/测试报告.md)。
- **构建与静态检查**：aapt2/javac/d8/apksigner 通过；`aapt2 dump badging` 确认 `com.dsh.shiftroster`、versionCode 1 / versionName 1.0、minSdk 26 / targetSdk 34、仅 `POST_NOTIFICATIONS`、无 INTERNET；v2/v3 签名校验通过。
- **xlsx 校验**：openpyxl 3.1.5 可打开；`排班明细` 32×8（表头 + 31 天）、冻结 A2、金额格式 `"¥"#,##0.00`；`月度汇总` 20 行，合计与统计一致。
- **真机**：Yan's Pad 横屏 2880×1800；安装与首页/月历/今日弹层/统计/设置 5 个页面冒烟通过，5 张截图即来自真机。未逐项真机验证的出口（导出保存、恢复、通知弹出、改班保存）在测试报告的“未覆盖/风险”中列明。

### 代码片段

> 完整源码未公开；以下摘自 `app/src/com/dsh/shiftroster/core/RosterEngine.java` **L17–L47**，与仓库内实际代码一致。

```java
    /** 正模：即使 a 为负也返回 [0, m) 内的结果（支持日期早于起始日）。 */
    public static int floorMod(long a, int m) {
        if (m <= 0) return 0;
        long r = a % m;
        if (r < 0) r += m;
        return (int) r;
    }

    public static int safeLen(RosterState state) {
        if (state == null) return 0;
        List<String> steps = state.effectiveSteps();
        return steps == null ? 0 : steps.size();
    }

    /** 日期 d 在周期里的下标（0 起）：floorMod(daysBetween(startDate, d) + startIndex, len)。 */
    public static int cycleIndex(RosterState state, LocalDate date) {
        int len = safeLen(state);
        if (len == 0 || date == null) return 0;
        LocalDate start = state.startDate == null ? date : state.startDate;
        long diff = Dates.daysBetween(start, date);
        return floorMod(diff + state.startIndex, len);
    }

    /** 周期默认班次 id（不看覆盖）：d 可以早于 startDate，也可以跨月/跨年。 */
    public static String cycleShiftId(RosterState state, LocalDate date) {
        int len = safeLen(state);
        if (len == 0 || date == null) return ShiftTypes.REST;
        int idx = cycleIndex(state, date);
        String id = state.effectiveSteps().get(idx);
        return ShiftTypes.exists(state, id) ? id : ShiftTypes.REST;
    }
```

`cycleIndex` 是整套排班的地基：`daysBetween` 用 `ChronoUnit.DAYS` 取绝对天数差，再经 `floorMod` 折进周期；`cycleShiftId` 只负责“周期默认”，覆盖逻辑由 `dayOn` 在外层叠加，所以“默认 / 覆盖 / 恢复默认”天然一致。详见 [`docs/技术实现.md`](docs/技术实现.md) 的算法与工程细节。

### 项目结构

```
portfolio/repos/shift-roster/
├── README.md / LICENSE / .gitignore / releases/ShiftCal-v1.0.apk / screenshots/01-home.png…05-settings.png  # 公开
├── docs/                                 # 公开：使用说明 / 技术实现 / 开发日志 / 测试报告
├── screenshot-plan.md                    # 本地，不公开
├── app/                                  # 本地，不公开：AndroidManifest.xml、res/、src/com/dsh/
│   └── src/com/dsh/                      # shiftroster/（MainActivity、core/、data/、ui/）+ kit/（Ui/Sheet/JsonFile/Saf/Notify/Xlsx…）
├── test/TestMain.java                    # 29 个 JVM 用例（本地）
├── app.properties                        # 包名 / 版本 / 测试入口（本地）
├── build/                                # 本地构建与测试产物
└── dev/StoreCheck.java                   # 本地数据自检
```

### 演示 / 自动化入口

| extra | 作用 |
| --- | --- |
| `demo=true` | 仅当数据为空（未配置且无覆盖）时写入示例数据；已有数据不会被覆盖 |
| `tab=0..3` | 直接打开首页 / 月历 / 统计 / 设置 |
| `sheet=day` | 首帧后打开今天的详情弹层（无 `tab` 时默认落在月历） |
| `sheet=override` | 首帧后打开今天的改班弹层 |

```sh
adb shell am start -n com.dsh.shiftroster/.MainActivity --ez demo true --ei tab 0
adb shell am start -n com.dsh.shiftroster/.MainActivity --ez demo true --ei tab 1 --es sheet day
```

入口在 `onCreate` 消费后即移除 `demo`/`sheet` extra；旋转或切换大字重建时不会重复弹层。示例数据相对今天生成：今天夜班、明天夜班、后天休息、大后天休息，并在 `today−2` 换夜班、`today+4` 加班、`today+6` 请假。

### 已知限制与 Roadmap

- 仅单用户、单套生效排班；不支持多套班表并行或多人协作；自定义周期上限 28 步、自定义班次上限 24 个；导出 xlsx 仅用于查看，不能导回 App。
- 提醒为非精确调度（`AlarmManager` 非精确 + 本地通知），省电策略下可能延迟几分钟；不申请精确闹钟权限。
- 修改班次定义会按当前定义重算历史日期；覆盖只记 id，不保留当时的时间/津贴快照。
- 节假日倍率、法定三倍工资、个税、跨月结转等薪酬级计算未做；统计仅按班次定义累计。
- Roadmap：节假日/倍率与自定义津贴周期；多套排班切换；主屏幕小组件（今日班次 + 下次提醒）；导出月历 ICS；数据加密备份。

---

## 版本记录

| 版本 | 内容 |
| --- | --- |
| 1.0 | 首发：5 套预设 + 自定义周期、覆盖改班、11h 休息间隔、月历、月度统计、xlsx 导出、7 天上班提醒、JSON 备份/恢复、大字模式、演示入口与 29 个 JVM 单测。 |

需求澄清、关键决策、迭代与复盘见 [`docs/开发日志.md`](docs/开发日志.md)；面向用户的安装与操作步骤见 [`docs/使用说明.md`](docs/使用说明.md)。

## 常见问题

**装好后第一次打开是空的，没数据？** 这是有意的：首次不自动塞示例。点「使用默认四班三运转」直接开始，或点「载入示例数据看看」先逛一圈；已有数据时载入示例会先确认再覆盖。

**换班为什么要警告“休息不足 11 小时”？** 夜班 20:00–次日 08:00 后接次日早班 08:00，间隔是 0 小时。系统只做提示，不阻止保存；你可以点「仍要保存」。

**改了班次时间，为什么上个月的统计也变了？** 覆盖记录只保存“班次 id + 备注”，统计按当前班次定义实时计算。这样改一次定义处处生效，但历史不会保留旧时间/旧津贴；需要留档请在修改前导出 xlsx 或 JSON。

**提醒为什么没弹？** 先看「设置 → 上班提醒」是否显示已授权；未授权时点「开启通知权限」再点「测试提醒」。提醒走系统省电调度，可能延迟几分钟；休息日和请假不提醒。

**数据存在哪？卸载会丢吗？** 只存在本机 App 私有目录，不联网、不上传、无账号；备份与 xlsx 含排班、换班备注（如“家里有事”）和班次设置，转发前请确认对象。卸载会清空，请先在「设置 → 导出备份」保存 JSON；换机后「恢复备份」即可。

**导出的 Excel 能再导回来吗？** 不能。xlsx 是给人看/交表的；需要换机或恢复请用 JSON 备份。

## 许可证

[MIT](LICENSE)
