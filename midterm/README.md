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
<img src="images/15-search-none.png" width="200">
<img src="images/01-list-empty.png" width="200">
</p>

从左到右：输入 `android` 后，标题含 `Android` 的「Android 期中实验」与正文含 `android` 的笔记同时命中；输入 `zzz` 没有匹配时提示「没有找到匹配的笔记，换个关键词试试」；一条笔记都没有时提示「还没有笔记，点右上角「新建」写第一条吧」——空状态文案按是否处于搜索区分，不会出现"没笔记"和搜索结果混在一起的情况。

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

### 4.1 界面美化

<p align="center">
<img src="images/01-list-empty.png" width="200">
<img src="images/06-editor.png" width="200">
<img src="images/09-new-note.png" width="200">
<img src="images/10-title-editor.png" width="200">
</p>

从左到右：空列表状态、编辑页、新建笔记页、修改标题页。

具体改动：

- **列表页**：`notes_list.xml` 自定义标题栏（左「我的笔记」、右「＋ 新建」与「⋮」）+ 搜索框 + `ListView`，`note_item.xml` 改成三行卡片（标题 / 正文摘要 / 时间），卡片用 `GradientDrawable` 现场绘制 12dp 圆角与 1px 描边，不依赖图片资源。
- **编辑页 / 标题编辑页**：原来在 `NoActionBar` 主题下会塌成一条窄带，本次把两个页面都改成与列表页一致的自定义标题栏（‹ 返回 / 标题 / 保存），正文用 `LinedEditText` 保持横线书写效果，并加了「在这里记录你的想法…」提示；标题编辑页换成圆角输入框，与编辑页风格统一。
- **配色与文案**：品牌蓝 `#2563EB` 作为主色，按钮、搜索框、保存文字都用这一套；按钮与搜索框各自做成 `bg_btn_primary.xml`、`bg_search.xml` 形状 drawable；所有文案（菜单、提示、Toast、空状态）都放在 `strings.xml`，代码里不留中文字面量。
- **空状态**：`ListView` 用 `setEmptyView()` 绑定提示文案，没有笔记时给出「还没有笔记，点右上角「新建」写第一条吧」，而不是一片空白。

### 4.2 收藏星标

<p align="center">
<img src="images/04-context-menu.png" width="230">
<img src="images/05-starred.png" width="230">
</p>

左：长按卡片弹出菜单，选择「收藏 / 取消收藏」；右：收藏后的笔记置顶显示，右上角星标变成金色。

实现要点：`starred` 是数据库新增的 `INTEGER` 列，`toggleStar()` 只 update 这一列，**不碰 `modified`**，因此收藏动作不会把笔记的修改时间改掉；排序规则里固定以 `starred DESC` 打头，收藏项自然浮到最前：

```java
ContentValues values = new ContentValues();
values.put(NotePad.Notes.COLUMN_NAME_STARRED, starred ? 0 : 1);
getContentResolver().update(noteUri, values, null, null);
```

星标本身是一个 `TextView`，`ViewBinder` 里根据 `starred` 值切换 `star_on` / `star_off` 两种颜色（金色 / 浅灰），未收藏时星标也在，只是弱化显示，位置不会跳动。

### 4.3 导出为 txt

<p align="center">
<img src="images/07-export-dialog.png" width="230">
<img src="images/08-export-done.png" width="230">
</p>

左：长按菜单点「导出为 txt」后拉起系统「保存到文件」界面，文件名已按笔记标题预填为 `会议记录.txt`；右：保存完成后回到列表并提示导出位置。

用的是存储访问框架，不申请存储权限，也不拼 `/sdcard` 路径：

```java
Intent intent = new Intent(Intent.ACTION_CREATE_DOCUMENT);
intent.addCategory(Intent.CATEGORY_OPENABLE);
intent.setType("text/plain");
intent.putExtra(Intent.EXTRA_TITLE, title + ".txt");
startActivityForResult(intent, REQUEST_EXPORT);
```

用户选好位置后在 `onActivityResult` 里用 `openOutputStream()` 写入，编码固定 UTF-8，内容为「标题 + 空行 + 正文」，可在电脑或其他 App 直接打开。

### 4.4 笔记底色

<p align="center">
<img src="images/11-note-color.png" width="230">
</p>

长按菜单点「笔记颜色」，在对话框里选白 / 蓝 / 绿 / 黄 / 粉 / 紫六种底色，只对当前这一条笔记生效，退出应用重进仍然保留。

底色存在数据库的 `color` 列（0–5 对应六种颜色）。渲染时按编号现建 `GradientDrawable`，而不是给所有卡片共用同一个 drawable —— 共用会出现「改一条，所有卡片一起变色」的问题：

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

### 4.5 排序方式切换

<p align="center">
<img src="images/12-sort-dialog.png" width="230">
<img src="images/12-sort-title.png" width="230">
</p>

左：右上角「⋮」→「排序方式」，可选按修改时间、按标题、按创建时间；右：选中「按标题」后的列表，标题按拼音顺序排列。

排序字符串由 `buildSortOrder()` 统一拼装，收藏置顶作为固定前缀，其余字段按当前模式拼接：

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

选择结果写入 `SharedPreferences`（`notepad_prefs / sort_mode`），下次启动沿用上次的选择，不用每次重设。

### 4.6 从本地 txt 导入

<p align="center">
<img src="images/13-import-picker.png" width="230">
<img src="images/14-import-done.png" width="230">
</p>

左：右上角「⋮」→「导入 txt」，系统文件选择器列出设备中的 txt 文件；右：选中后提示「已导入：学习计划」，列表顶部出现对应新笔记。

导入与导出对称，同样走存储访问框架：`ACTION_OPEN_DOCUMENT` 拿 Uri，通过 `OpenableColumns.DISPLAY_NAME` 取文件名并去掉 `.txt` 作为标题，文件内容整体作为正文，用 `ContentValues` 插入 provider，时间戳与收藏标记由 provider 补默认值。

```java
String title = name.toLowerCase(Locale.ROOT).endsWith(".txt")
        ? name.substring(0, name.length() - 4) : name;
...
ContentValues v = new ContentValues();
v.put(NotePad.Notes.COLUMN_NAME_TITLE, title);
v.put(NotePad.Notes.COLUMN_NAME_NOTE, sb.toString().trim());
getContentResolver().insert(getIntent().getData(), v);
```

读取用 `BufferedReader` + UTF-8，异常时 Toast 提示「导入失败」而不是崩溃。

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

截图均在 Pixel 7 / API 36 模拟器（1080 × 2400，420dpi）上实际运行获得。

## 十、原工程与参考

项目骨架来自官方早期的数据库操作教程，实现细节可参考 [Android Sample--NotePad解析](https://blog.csdn.net/llfjfz/article/details/67638499)。本次改动集中在界面层（自定义标题栏、卡片列表）与列表页功能（搜索、收藏、底色、排序、导入导出），provider 的 URI 匹配与事务结构保持原样。
