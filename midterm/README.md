# NotePad 记事本应用 · 移动软件开发期中实验

在课程给定源码 [fjnu-cse/NotePad](https://github.com/fjnu-cse/NotePad) 的基础上完成的界面重构与功能扩展。原有骨架（ContentProvider + SQLite、列表 / 编辑 / 标题编辑三个页面）保留，在其上补齐了「列表显示时间戳」与「按标题或内容查询」两项基本要求，并实现了六项扩展功能。

- 姓名：令狐标霖　学号：121052024037
- 学院专业：福建师范大学 计算机与网络空间安全学院 软件工程
- 工程仓库：[linghubiaolin/AndroidLabs-121052024037](https://github.com/linghubiaolin/AndroidLabs-121052024037) 的 `midterm/` 目录

## 一、项目概述

原工程是 2012 年前后的一套示例代码，只演示 ContentProvider 的基本用法：列表只显示标题、没有搜索、界面是系统默认样式。本次改造做了三件事：

1. **补功能**——时间戳、搜索，以及收藏、导出、底色、排序、导入等扩展；
2. **重写界面**——放弃系统 ActionBar，改为自定义标题栏 + 卡片式列表，统一品牌色 `#2563EB`；
3. **升级数据层**——数据库版本由 2 升到 4，新增 `starred`（收藏）与 `color`（底色）两列，两次升级都用 `ALTER TABLE ... ADD COLUMN`，不删表、不丢旧笔记。

包名仍为 `com.example.android.notepad`，数据仍由 authority 为 `com.google.provider.NotePad` 的 `ContentProvider` 提供，数据库文件为 `note_pad.db`。

<p align="center">
<img src="images/02-list-time.png" width="220">
</p>

上图为改造后的列表页：四张卡片分别显示标题、正文摘要与最后修改时间，收藏项置顶并带金色星标。

## 二、功能一览

| 序号 | 功能 | 类型 | 入口 | 截图 |
| --- | --- | --- | --- | --- |
| 1 | 列表显示笔记条目时间戳 | 基本要求 | 列表页每张卡片第三行 | [图 3-1](#31-笔记列表显示时间戳) |
| 2 | 按标题或内容搜索笔记 | 基本要求 | 列表页顶部搜索框 | [图 3-2](#32-按标题或内容搜索) |
| 3 | 界面美化（卡片 / 自定义标题栏 / 空状态） | 扩展功能 | 全局 | [图 4-1](#41-界面美化) |
| 4 | 收藏星标，收藏项置顶 | 扩展功能 | 长按菜单「收藏 / 取消收藏」 | [图 4-2](#42-收藏星标) |
| 5 | 单条笔记导出为 txt | 扩展功能 | 长按菜单「导出为 txt」 | [图 4-3](#43-导出为-txt) |
| 6 | 单条笔记更换底色（六色） | 扩展功能 | 长按菜单「笔记颜色」 | [图 4-4](#44-笔记底色) |
| 7 | 排序方式切换（修改时间 / 标题 / 创建时间） | 扩展功能 | 右上角「⋮」→「排序方式」 | [图 4-5](#45-排序方式切换) |
| 8 | 从本地 txt 导入笔记 | 扩展功能 | 右上角「⋮」→「导入 txt」 | [图 4-6](#46-从本地-txt-导入) |

基本要求 2 项 + 扩展功能 6 项，均已在本机模拟器上实际运行并通过截图验证。

## 三、基本要求

### 3.1 笔记列表显示时间戳

<p align="center">
<img src="images/02-list-time.png" width="230">
<img src="images/06-editor.png" width="230">
</p>

左：列表中每条笔记都带最后修改时间（`2026-11-18 16:02` 这样的格式）；右：进入编辑页修改后返回，列表时间随之更新。

实现方式：数据库里 `modified` 存的是毫秒长整数，不在存储层改成字符串，而是在 `SimpleCursorAdapter` 的 `ViewBinder` 里格式化，这样 provider 返回的 Cursor 结构不变，其他页面复用同一套数据：

```java
private static final SimpleDateFormat TIME_FORMAT =
        new SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault());
...
} else if (id == R.id.time) {
    long modified = cursor.getLong(columnIndex);
    ((TextView) view).setText(TIME_FORMAT.format(new Date(modified)));
    return true;
}
```

同一个 `ViewBinder` 里还处理了两种边界情况：标题为空时显示「（无标题笔记）」，正文为空时显示「（空笔记，点击进入编辑）」，正文中的换行在摘要里替换成空格，保证卡片高度统一。

### 3.2 按标题或内容搜索

<p align="center">
<img src="images/03-search.png" width="200">
<img src="images/16-search-chinese.png" width="200">
<img src="images/15-search-none.png" width="200">
<img src="images/01-list-empty.png" width="200">
</p>

从左到右：输入 `android` 后，标题含 `Android` 的「Android 期中实验」与正文含 `android` 的笔记同时命中；输入中文「笔记」命中标题含该词的「读书笔记」，说明 `LIKE` 查询对中文同样有效；输入 `zzz` 没有匹配时提示「没有找到匹配的笔记，换个关键词试试」；一条笔记都没有时提示「还没有笔记，点右上角「新建」写第一条吧」——空状态文案按是否处于搜索区分，不会出现"没笔记"和搜索结果混在一起的情况。

搜索没有在内存里过滤，而是把关键字直接下推给 ContentProvider，用 `LIKE` 同时匹配标题和正文两列，输入框的 `TextWatcher` 每次内容变化就重新查询：

```java
if (!keyword.isEmpty()) {
    selection = "(" + NotePad.Notes.COLUMN_NAME_TITLE + " LIKE ? OR "
            + NotePad.Notes.COLUMN_NAME_NOTE + " LIKE ?)";
    String like = "%" + keyword + "%";
    selectionArgs = new String[]{like, like};
}
Cursor cursor = getContentResolver().query(
        uri, PROJECTION, selection, selectionArgs, buildSortOrder());
mAdapter.changeCursor(cursor);
```

列表页还注册了 `ContentObserver` 监听 notes URI，编辑页保存、删除、导入之后列表会自动刷新，不需要手动下拉。

## 四、扩展功能

共六项扩展功能，每项都按「功能说明 → 使用方式 → 实现要点 → 细节与边界」四个角度说明。

### 4.1 界面美化

<p align="center">
<img src="images/01-list-empty.png" width="200">
<img src="images/06-editor.png" width="200">
<img src="images/09-new-note.png" width="200">
<img src="images/10-title-editor.png" width="200">
</p>

从左到右：空列表状态、编辑页、新建笔记页、修改标题页。

**功能说明**：原工程的界面是 2012 年的系统默认样式——顶部一条灰色 ActionBar、列表项只有一行标题、编辑页只有一块无提示的输入框。这一项不改功能，而是把三个页面统一成一套现代卡片风格，让应用看起来像一个能日常使用的记事本，而不是课堂示例。

**使用方式**：无需操作，进入应用即生效；列表页、编辑页、标题编辑页三处保持一致。

**实现要点**：

- **列表页**：`notes_list.xml` 用自定义标题栏（左「我的笔记」、右「＋ 新建」与「⋮」）+ 圆角搜索框 + `ListView` 三段式结构替换系统 ActionBar；`note_item.xml` 改为三行卡片（标题 / 正文摘要 / 时间），卡片背景用 `GradientDrawable` 现场绘制 12dp 圆角与 1px 描边，不依赖任何图片资源，换主题只需改颜色值。列表 `ListView` 的 id 保持系统的 `@android:id/list`，`ListActivity` 才能接管。
- **编辑页 / 标题编辑页**：这两个页面原来在 `NoActionBar` 主题下会塌成一条细窄的输入带，本次重写 `note_editor.xml` 与 `title_editor.xml`，套用与列表页一致的自定义标题栏（‹ 返回 / 页面标题 / 保存），正文用 `LinedEditText` 保留横线书写效果，并加「在这里记录你的想法…」提示；标题编辑页改成圆角输入框，与编辑页视觉统一。
- **配色与文案**：品牌蓝 `#2563EB` 作主色，按钮、搜索框描边、保存文字共用一套色板（`colors.xml`）；按钮与搜索框分别做成形状 drawable `bg_btn_primary.xml`、`bg_search.xml`；全部文案（菜单、提示、Toast、空状态）集中在 `strings.xml`，代码里不留中文字面量，便于统一改口径。

**细节与边界**：

- 空列表不再是一片空白，而是 `setEmptyView()` 绑定的提示文案，并且文案会随场景切换——没笔记时提示去新建，搜索无结果时提示换关键词（见 3.2）。
- 卡片的三行结构对超长内容做了截断：正文摘要把换行替换成空格并限制为一行，标题过长时由 `TextView` 单行省略，卡片高度始终一致，不会因为某条笔记很长而把整个列表撑乱。
- 三行文字的字号、颜色分层（标题加粗 17sp、摘要灰色 13sp、时间浅灰 12sp），扫视列表时能先看到标题、再看时间，符合记事本的阅读顺序。

### 4.2 收藏星标

<p align="center">
<img src="images/04-context-menu.png" width="230">
<img src="images/05-starred.png" width="230">
</p>

左：长按卡片弹出菜单，选择「收藏 / 取消收藏」；右：收藏后的笔记置顶显示，星标变成金色。

**功能说明**：记事本里常用的笔记（会议记录、待办）需要一直出现在最上面。这一项给每条笔记加一个收藏标记：收藏的笔记固定在列表顶部，并在卡片上显示金色星标，取消收藏后回到按时间排序的位置。状态存进数据库，卸载重装前一直保留。

**使用方式**：长按任意一张卡片 → 弹出上下文菜单 → 点「收藏 / 取消收藏」。同一个菜单项按当前状态切换语义，已收藏的笔记再点一次即取消，操作后底部弹出「已收藏，置顶显示」或「已取消收藏」的 Toast。

**实现要点**：`starred` 是数据库新增的 `INTEGER` 列（默认 0）。`toggleStar()` 先查当前值，再只 update 这一列，**不碰 `modified`**——否则收藏一下就把笔记的修改时间改了，时间戳功能会失真：

```java
ContentValues values = new ContentValues();
values.put(NotePad.Notes.COLUMN_NAME_STARRED, starred ? 0 : 1);
getContentResolver().update(noteUri, values, null, null);
```

排序规则里固定以 `starred DESC` 打头（见 4.5 的 `buildSortOrder()`），所以置顶不是靠"重新插入"实现的，收藏项自然浮到最前，取消后自动落回原位。

**细节与边界**：

- 星标是一个常驻的 `TextView`，`ViewBinder` 里按 `starred` 值切换 `star_on`（金色）/ `star_off`（浅灰）两种颜色。未收藏时星标也在，只是弱化——这样所有卡片的标题起始位置对齐，收藏与不收藏的列表不会左右跳动。
- 收藏不改变笔记内容、标题、底色，也不产生新的 `_id`，只是状态位翻转，因此可以反复切换而不会产生脏数据。
- 更新通过 `ContentResolver.update()` 走 provider，列表页的 `ContentObserver` 会收到通知并自动刷新，不需要手动下拉。

### 4.3 导出为 txt

<p align="center">
<img src="images/07-export-dialog.png" width="230">
<img src="images/08-export-done.png" width="230">
</p>

左：长按菜单点「导出为 txt」后拉起系统「保存到文件」界面，文件名已按笔记标题预填为 `会议记录.txt`；右：保存完成后回到列表并提示导出位置。

**功能说明**：把单条笔记导出成 `.txt`，方便备份、发给别人或在电脑上继续编辑。导出的是纯文本，「标题 + 空行 + 正文」，用记事本、VS Code、手机自带文件管理器都能直接打开。

**使用方式**：长按某条笔记 →「导出为 txt」→ 系统弹出保存界面，文件名已按笔记标题预填 → 选择目录（默认 Download）→ 点「保存」→ 返回列表并提示「已导出到：xxx.txt」。

**实现要点**：用存储访问框架（SAF）完成，不申请存储权限，也不拼 `/sdcard` 路径，Android 10 以上的分区存储规则下同样可用：

```java
Intent intent = new Intent(Intent.ACTION_CREATE_DOCUMENT);
intent.addCategory(Intent.CATEGORY_OPENABLE);
intent.setType("text/plain");
intent.putExtra(Intent.EXTRA_TITLE, title + ".txt");
startActivityForResult(intent, REQUEST_EXPORT);
```

用户选好位置后在 `onActivityResult` 里用 `openOutputStream()` 写入，编码固定 UTF-8（避免中文乱码），内容按「标题 + 空行 + 正文」拼接。

**细节与边界**：

- 标题为空时导出文件名退回默认值 `note.txt`，不会出现文件名只有 `.txt` 的情况。
- 导出前把待导出笔记的 `_id` 暂存在 `mExportNoteId`，等用户在系统界面确认后再按 id 查一次最新内容——这中间如果笔记被编辑过，导出的是最新版本。
- 写入失败（如存储空间不足、目标被占用）捕获异常并提示「导出失败，请重试」，不会让应用闪退；导出结束后 `mExportNoteId` 复位为 -1。
- 不覆盖原文件：写的是用户自己在系统保存界面里选定的 Uri，若目标已存在同名文件，覆盖与否由系统保存界面确认，应用侧不做静默替换。

### 4.4 笔记底色

<p align="center">
<img src="images/11-note-color.png" width="230">
</p>

蓝、绿、黄、粉四种底色的卡片（另有白、紫两色可选）。

**功能说明**：给笔记加颜色标签，用来区分类型——工作记录一种色、生活清单一种色、学习笔记一种色，扫一眼列表就能分辨，不必逐条读标题。颜色按条保存，不影响其他笔记。

**使用方式**：长按某条笔记 →「笔记颜色」→ 在对话框里选白 / 蓝 / 绿 / 黄 / 粉 / 紫六色之一 → 对话框关闭，该卡片立即变色。再长按一次可改色。

**实现要点**：颜色存在数据库的 `color` 列，取值 0–5 对应六种颜色（`CARD_COLORS` 数组）。渲染时按编号**现建** `GradientDrawable`，而不是给所有卡片共用一个 drawable：

```java
private GradientDrawable buildCardBackground(int colorIndex) {
    int idx = Math.max(0, Math.min(colorIndex, CARD_COLORS.length - 1));
    GradientDrawable bg = new GradientDrawable();
    bg.setColor(getColor(CARD_COLORS[idx]));
    bg.setCornerRadius(12 * density);
    bg.setStroke(Math.round(density), getColor(R.color.divider));
    return bg;
}
```

**细节与边界**：

- **为什么必须现建**：`Drawable` 是被所有 `ListView` 子项共享的对象，若给多个卡片设同一个 drawable 再改颜色，会出现在「改一条，所有卡片一起变色」的典型 bug。每条卡片各自 new 一个实例，颜色互不干扰。
- 越界保护：`Math.max(0, Math.min(colorIndex, 5))`，即使数据库里出现历史脏值（如 -1 或 7），也只会落到白色/紫色，不会因为数组越界崩溃。
- 颜色与卡片描边同时保留：`setStroke` 用统一的 `divider` 色，六种底色下卡片边界都清晰，白色卡片不会因为和白底同色而"消失"。
- 底色与收藏、排序互不影响：底色只改 `color` 列，不动 `starred` 和 `modified`，所以换色后收藏状态、时间戳、排序位置都不变。

### 4.5 排序方式切换

<p align="center">
<img src="images/12-sort-dialog.png" width="230">
<img src="images/12-sort-title.png" width="230">
</p>

左：右上角「⋮」→「排序方式」，可选按修改时间、按标题、按创建时间；右：选中「按标题」后的列表，标题按升序排列（`ORDER BY title ASC`，中文按字符编码顺序，英文按字母顺序）。

**功能说明**：列表默认按"最后修改时间"倒序，适合记事本；但笔记多了之后，按标题查找或按创建时间回顾更顺手。这一项提供三种排序方式，且选择会被记住，不用每次进来重设。

**使用方式**：点右上角「⋮」→ 选「排序方式」→ 在单选对话框里点一项（当前模式会预先勾选）→ 对话框关闭，列表立刻按新规则重排。

**实现要点**：排序字符串由 `buildSortOrder()` 统一拼装，收藏置顶作为固定前缀，其余字段按当前模式拼接：

```java
private String buildSortOrder() {
    int mode = getPreferences().getInt(KEY_SORT, 0);
    String rest;
    if (mode == 1) {
        rest = NotePad.Notes.COLUMN_NAME_TITLE + " ASC";
    } else if (mode == 2) {
        rest = NotePad.Notes.COLUMN_NAME_CREATE_DATE + " DESC";
    } else {
        rest = NotePad.Notes.COLUMN_NAME_MODIFICATION_DATE + " DESC";
    }
    return NotePad.Notes.COLUMN_NAME_STARRED + " DESC, " + rest;
}
```

**细节与边界**：

- `buildSortOrder()` 同时被普通查询和搜索查询复用，因此搜索结果的排序规则与列表完全一致，不会出现"搜索后顺序乱掉"的割裂感。
- 收藏项始终置顶：无论选哪种排序，`starred DESC` 都是第一关键字，收藏与排序两个功能不会互相顶掉。
- 选择写入 `SharedPreferences`（`notepad_prefs / sort_mode`），`onCreate` 时读取默认值 0，进程被杀后重进仍保留上次选择。
- 三种模式的时间方向有区别：修改时间与创建时间用 `DESC`（新的在前），标题用 `ASC`（符合字母/拼音查阅习惯）。
- 切换排序只改变查询的 `ORDER BY`，不重新插入数据、不改时间戳。

### 4.6 从本地 txt 导入

<p align="center">
<img src="images/13-import-picker.png" width="230">
<img src="images/14-import-done.png" width="230">
</p>

左：右上角「⋮」→「导入 txt」，系统文件选择器列出设备中的 txt 文件；右：选中后提示「已导入：学习计划」，列表顶部出现对应新笔记。

**功能说明**：与 4.3 的导出对称，把设备里的 `.txt` 文件读成一条新笔记：文件名作标题，全文作正文。适合把电脑上写好的笔记、别人发的文本，一次性搬进记事本。

**使用方式**：点右上角「⋮」→「导入 txt」→ 系统文件选择器列出设备中的文本文件 → 选中一个 `学习计划.txt` → 返回列表，Toast 提示「已导入：学习计划」，列表顶部出现同名笔记（导入后 `modified` 是当前时间，因此按默认排序落在最前）。

**实现要点**：同样走存储访问框架，`ACTION_OPEN_DOCUMENT` 拿 Uri，通过 `OpenableColumns.DISPLAY_NAME` 取真实文件名并去掉 `.txt` 作为标题，用 `ContentValues` 插入 provider：

```java
String title = name.toLowerCase(Locale.ROOT).endsWith(".txt")
        ? name.substring(0, name.length() - 4) : name;
...
ContentValues v = new ContentValues();
v.put(NotePad.Notes.COLUMN_NAME_TITLE, title);
v.put(NotePad.Notes.COLUMN_NAME_NOTE, sb.toString().trim());
getContentResolver().insert(getIntent().getData(), v);
```

**细节与边界**：

- 标题兜底三级：先取 `DISPLAY_NAME`，取不到退回 Uri 的最后一段，再取不到才用「无标题笔记」；后缀判断用 `toLowerCase(Locale.ROOT)`，`.TXT`、`.Txt` 同样能去掉。
- 时间戳与收藏标记不手动赋值，交给 provider 的 `insert()` 补默认值（`created`/`modified` 为当前时间、`starred=0`、`color=0`），避免外部插入时出现 `NULL` 列导致列表渲染异常。
- 读取失败（文件被删、权限被撤、编码异常）在 `catch` 里统一提示「导入失败」，界面停在列表页而不是崩溃。
- 只读取 `text/plain` 类型，系统文件选择器自动过滤掉图片、PDF 等无关文件，用户不会选错类型。
- 导入后不修改原文件，只做读取，原 txt 仍保留在设备上。

## 五、技术实现要点

### 5.1 数据层与数据库升级

表结构：

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `_id` | INTEGER PRIMARY KEY AUTOINCREMENT | 主键 |
| `title` | TEXT | 标题 |
| `note` | TEXT | 正文 |
| `created` | INTEGER | 创建时间（毫秒） |
| `modified` | INTEGER | 最后修改时间（毫秒） |
| `starred` | INTEGER | 是否收藏，0 / 1，v3 新增 |
| `color` | INTEGER | 底色编号 0–5，v4 新增 |

`onUpgrade` 分两段按版本号递进，只加列不删表：

```java
if (oldVersion < 3) {
    db.execSQL("ALTER TABLE " + NOTE_TABLE_NAME + " ADD COLUMN " + COLUMN_NAME_STARRED + " INTEGER DEFAULT 0");
}
if (oldVersion < 4) {
    db.execSQL("ALTER TABLE " + NOTE_TABLE_NAME + " ADD COLUMN " + COLUMN_NAME_COLOR + " INTEGER DEFAULT 0");
}
```

新增的两列同时登记进 `projectionMap` 与 `NotePad` 契约类，`insert()` 里补默认值（`starred=0`、`color=0`、标题「无标题笔记」），保证外部通过 ContentResolver 插入时不会出现 `NULL` 列导致列表渲染异常。

### 5.2 列表页渲染

列表页沿用 `ListActivity` + `SimpleCursorAdapter`，列与控件用 `to` / `from` 数组一一映射，格式化与兜底逻辑集中在 `setViewValue()` 里；`changeCursor()` 负责关闭上一个 Cursor，避免泄漏；`onDestroy()` 里反注册 `ContentObserver`。列表 `ListView` 的 id 使用系统 `@android:id/list`，`ListActivity` 才能正确接管。

### 5.3 代码规范

- 常量集中定义：请求码 `REQUEST_EXPORT` / `REQUEST_IMPORT`、偏好键 `KEY_SORT`、投影数组 `PROJECTION`、颜色数组 `CARD_COLORS` 都在类顶部；
- 文案全部走 `strings.xml`，代码中无中文字面量；
- 每个功能一个独立方法（`toggleStar` / `startExport` / `importTxt` / `showSortDialog` / `showColorDialog` / `buildCardBackground`），方法职责单一，便于定位问题；
- 无第三方依赖，`build.gradle` 只保留 AndroidX 之外的最小集合，构建产物干净。

## 六、目录结构

```
midterm/
├── app/src/main/java/com/example/android/notepad/
│   ├── NotesList.java        列表页：时间戳、搜索、收藏、底色、导出、导入、排序
│   ├── NoteEditor.java       编辑页：自定义标题栏、正文编辑、自动保存
│   ├── TitleEditor.java      修改标题页
│   ├── NotePad.java          契约类：表名、列名、Uri 常量
│   ├── NotePadProvider.java  数据层：建表、版本升级、增删改查
│   └── NotesLiveFolder.java  原示例遗留文件，未在 Manifest 注册
├── app/src/main/res/
│   ├── layout/   notes_list.xml、note_item.xml、note_editor.xml、title_editor.xml
│   ├── drawable/ bg_card.xml、bg_search.xml、bg_btn_primary.xml
│   ├── menu/     list_context_menu.xml、list_overflow.xml、list_options_menu.xml
│   └── values/   strings.xml、colors.xml、themes.xml
├── images/                   运行截图（见第九节清单）
├── build.gradle              根构建脚本
└── README.md                 本文件
```

## 七、编译与运行

环境：Windows 11 + Android Studio 内置 JDK 17，Gradle 9.9.1 + AGP 9.4.1，compileSdk 37 / minSdk 24 / targetSdk 37；仓库顺序为阿里云镜像 → `google()` → `mavenCentral()`。

```bash
# 命令行构建
set JAVA_HOME=C:\Program Files\Android\Android Studio\jbr
gradlew.bat assembleDebug

# 安装到已启动的模拟器并启动列表页
adb install -r app\build\outputs\apk\debug\app-debug.apk
adb shell am start -S -n com.example.android.notepad/.NotesList
```

注意事项：工程目录不要含中文字符，否则 AGP 会报 `non-ASCII characters`；`local.properties` 里的 `sdk.dir` 指向本机 SDK，该文件不入库。

## 八、功能验证步骤

安装后从列表页出发，按下列操作即可复现全部功能，预期结果与本文截图一致：

| 功能 | 操作 | 预期结果 |
| --- | --- | --- |
| 时间戳 | 打开应用，观察列表每张卡片底部 | 显示 `yyyy-MM-dd HH:mm` 格式的修改时间；点进某条笔记，用键盘输入「保存」后返回，该条时间更新 |
| 搜索 | 顶部搜索框输入 `android` | 列表实时过滤为标题或正文含该词的笔记；输入 `zzz` 显示「没有找到匹配的笔记」，清空后恢复全部 |
| 界面美化 | 观察标题栏、搜索框、卡片、按钮 | 自定义标题栏 + 圆角搜索框 + 描边卡片，主色为 `#2563EB`；空列表时有提示文案 |
| 收藏星标 | 长按某条笔记 →「收藏 / 取消收藏」 | 星标变金色且该条置顶；再次长按可取消，星标变浅灰并回到原位置 |
| 导出 txt | 长按某条笔记 →「导出为 txt」→ 在系统保存页确认文件名 → 保存 | 提示「已导出到：xxx.txt」，用文件管理器打开可见「标题 + 空行 + 正文」 |
| 笔记底色 | 长按某条笔记 →「笔记颜色」→ 选蓝 / 绿 / 黄 / 粉 / 紫 | 仅该条卡片变色，其余不变；杀掉进程重进仍然保留 |
| 排序 | 右上角「⋮」→「排序方式」→ 选「按标题」 | 列表按标题升序排列（收藏项仍置顶）；重启应用后仍是「按标题」 |
| 导入 txt | 右上角「⋮」→「导入 txt」→ 选择设备中的 `学习计划.txt` | 提示「已导入：学习计划」，列表顶部新增一条同名笔记，正文为该文件内容 |

## 九、截图清单

| 文件 | 内容 |
| --- | --- |
| `images/01-list-empty.png` | 空列表页：标题栏 + 搜索框 + 空状态提示 |
| `images/02-list-time.png` | 四条笔记的卡片列表，带日期时间时间戳 |
| `images/03-search.png` | 搜索 `android` 同时命中标题与正文 |
| `images/04-context-menu.png` | 长按卡片的上下文菜单（含笔记颜色、导出、修改标题） |
| `images/05-starred.png` | 收藏后置顶 + 金色星标 |
| `images/06-editor.png` | 编辑页：‹ 返回 / 标题 / 保存 + 划线正文 |
| `images/07-export-dialog.png` | 系统保存界面，文件名预填 `会议记录.txt` |
| `images/08-export-done.png` | 导出完成后回到列表 |
| `images/09-new-note.png` | 新建笔记页正文输入 |
| `images/10-title-editor.png` | 修改标题页：圆角输入框 |
| `images/11-note-color.png` | 蓝 / 绿 / 黄 / 粉四种底色的卡片 |
| `images/12-sort-dialog.png` | 排序方式对话框，「按标题」选中 |
| `images/12-sort-title.png` | 按标题排序后的列表 |
| `images/13-import-picker.png` | 文件选择页，含 `学习计划.txt`、`会议记录.txt` |
| `images/14-import-done.png` | 导入成功提示与新笔记 |
| `images/15-search-none.png` | 搜索无匹配时的空状态提示 |
| `images/16-search-chinese.png` | 搜索中文关键字「笔记」命中「读书笔记」 |

截图均在 Pixel 7 / API 36 模拟器（1080 × 2400，420dpi）上实际运行获得。

## 十、原工程与参考

项目骨架来自官方早期的数据库操作教程，实现细节可参考 [Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)。本次改动集中在界面层（自定义标题栏、卡片列表）与列表页功能（搜索、收藏、底色、排序、导入导出），provider 的 URI 匹配与事务结构保持原样。
