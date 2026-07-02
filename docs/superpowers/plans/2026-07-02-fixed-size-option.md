# 固定大小选项 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 新增"固定大小"选项，启用后黑洞跳过 40 秒生长动画，永远保持在用户滑块设定的固定尺寸。

**Architecture:** 在 `BlackholeConfig` 增加 `fixedSize` (bool) + `fixedLevel` (float 0.1–1.0)。shader 增加 `uFixedSize` (int) + `uFixedLevel` (float) 两个 uniform。`buildFragmentShader()` 把 `iTime / DEMO_GROW_SEC` 替换为条件表达式，根据 `uFixedSize` 决定用 `uFixedLevel` 还是时间增长值。配置文件第二行扩展两个字段，向后兼容旧 6 字段格式。

**Tech Stack:** C++17, OpenGL 3.3, GLSL, ImGui, Win32, MinGW-w64/MSYS2 UCRT64。无测试框架——用构建成功 + 运行时视觉验证替代单元测试。

**Note:** 本仓库无 git 仓库（`.git` 不存在），跳过 commit 步骤。每步以"构建+运行"作为验证手段。

---

## File Structure

| 文件 | 改动类型 | 责任 |
|------|---------|------|
| `src/gui_config.h` | Modify | `BlackholeConfig` 结构新增两个字段 |
| `src/gui_config.cpp` | Modify | 持久化（save/load 第二行扩展两字段）+ UI（复选框+滑块） |
| `shaders/frag_desktop_header.glsl` | Modify | 新增两个 uniform 声明 |
| `src/main.cpp` | Modify | `buildFragmentShader()` 替换生长表达式 + 渲染循环上传两个 uniform |

---

## Task 1: 配置结构新增字段

**Files:**
- Modify: `src/gui_config.h:21-39` (BlackholeConfig 结构)

- [ ] **Step 1: 在 BlackholeConfig 中添加两个字段**

打开 [src/gui_config.h](src/gui_config.h)，定位到 `struct BlackholeConfig`（约第 21 行）。在 `bool autoStart = false;` 之后、`bool confirmed = false;` 之前插入：

```cpp
    bool  fixedSize   = false;  // 启用固定大小（跳过生长动画）
    float fixedLevel   = 1.0f;   // 固定大小值 (0.1=最小, 1.0=完整)
```

- [ ] **Step 2: 验证编译**

运行构建命令（PowerShell）：

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS - blackhole.exe`。新字段有默认值，不会破坏现有代码。

---

## Task 2: 配置文件持久化

**Files:**
- Modify: `src/gui_config.cpp:67-132` (SavePresetsToFile + LoadPresetsFromFile)

- [ ] **Step 1: 修改 SavePresetsToFile 写入新字段**

打开 [src/gui_config.cpp](src/gui_config.cpp)，定位到 `SavePresetsToFile` 第 74 行：

```cpp
fprintf(f, "%d %d %.3f %d %d %d\n", cfg.mode, cfg.idleSec, cfg.slotSec, cfg.playMode, (int)cfg.videoAsIdle, (int)cfg.autoStart);
```

替换为：

```cpp
fprintf(f, "%d %d %.3f %d %d %d %d %.3f\n", cfg.mode, cfg.idleSec, cfg.slotSec, cfg.playMode, (int)cfg.videoAsIdle, (int)cfg.autoStart, (int)cfg.fixedSize, cfg.fixedLevel);
```

- [ ] **Step 2: 修改 LoadPresetsFromFile 读取新字段**

同文件，定位到 `LoadPresetsFromFile` 第 104 行。当前是：

```cpp
int mode=1, idle=300, pmode=1, vidAsIdle=0, autoSt=0; float ss=5.25f;
int nf = sscanf(line, "%d %d %f %d %d %d", &mode, &idle, &ss, &pmode, &vidAsIdle, &autoSt);
if (nf >= 3) {
    cfg.mode = mode; cfg.idleSec = idle; cfg.slotSec = ss; cfg.playMode = pmode;
    cfg.videoAsIdle = (nf >= 5) ? (bool)vidAsIdle : false;
    cfg.autoStart = (nf >= 6) ? (bool)autoSt : false;
    if (!fgets(line, sizeof(line), f)) { fclose(f); return false; }
} else {
    cfg.mode = 1; cfg.idleSec = 300; cfg.slotSec = 5.25f; cfg.playMode = 1;
    cfg.videoAsIdle = false; cfg.autoStart = false;
}
```

替换为：

```cpp
int mode=1, idle=300, pmode=1, vidAsIdle=0, autoSt=0, fixedSz=0; float ss=5.25f, fixedLvl=1.0f;
int nf = sscanf(line, "%d %d %f %d %d %d %d %f", &mode, &idle, &ss, &pmode, &vidAsIdle, &autoSt, &fixedSz, &fixedLvl);
if (nf >= 3) {
    cfg.mode = mode; cfg.idleSec = idle; cfg.slotSec = ss; cfg.playMode = pmode;
    cfg.videoAsIdle = (nf >= 5) ? (bool)vidAsIdle : false;
    cfg.autoStart = (nf >= 6) ? (bool)autoSt : false;
    cfg.fixedSize = (nf >= 7) ? (bool)fixedSz : false;
    cfg.fixedLevel = (nf >= 8) ? fixedLvl : 1.0f;
    if (!fgets(line, sizeof(line), f)) { fclose(f); return false; }
} else {
    cfg.mode = 1; cfg.idleSec = 300; cfg.slotSec = 5.25f; cfg.playMode = 1;
    cfg.videoAsIdle = false; cfg.autoStart = false;
    cfg.fixedSize = false; cfg.fixedLevel = 1.0f;
}
```

- [ ] **Step 3: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。旧 v4 文件（6 字段）仍可读取——`sscanf` 返回 6 时 `nf >= 7` 为假，`fixedSize` 默认 `false`，向后兼容。

---

## Task 3: 配置面板 UI

**Files:**
- Modify: `src/gui_config.cpp:201` (左栏，"开机自启"复选框后)

- [ ] **Step 1: 在"开机自启"后添加固定大小 UI**

打开 [src/gui_config.cpp](src/gui_config.cpp)，定位到第 201 行：

```cpp
ImGui::Checkbox("开机自启", &cfg.autoStart);
```

在该行之后插入：

```cpp
ImGui::Checkbox("固定大小", &cfg.fixedSize);
if (cfg.fixedSize) {
    ImGui::SliderFloat("大小", &cfg.fixedLevel, 0.1f, 1.0f, "%.0f%%");
    if (cfg.fixedLevel < 0.1f) cfg.fixedLevel = 0.1f;
    if (cfg.fixedLevel > 1.0f) cfg.fixedLevel = 1.0f;
}
```

- [ ] **Step 2: 验证编译并运行配置面板**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。运行 `build/blackhole.exe`，配置面板应在"开机自启"下方看到"固定大小"复选框，勾选后出现"大小"滑块（10%–100%）。

---

## Task 4: Shader uniform 声明

**Files:**
- Modify: `shaders/frag_desktop_header.glsl:23` (在 uBornProgress 后)

- [ ] **Step 1: 在 frag_desktop_header.glsl 添加两个 uniform**

打开 [shaders/frag_desktop_header.glsl](shaders/frag_desktop_header.glsl)，定位到第 23 行：

```glsl
uniform float uBornProgress = 1.0;
```

在该行之后插入：

```glsl
uniform int   uFixedSize   = 0;     // 0=正常生长, 1=固定大小
uniform float uFixedLevel   = 1.0;   // 固定大小值 (0.1~1.0)
```

- [ ] **Step 2: 同步 build 目录的副本**

构建脚本会把 `shaders/` 复制到 `build/shaders/`，无需手动操作。但为了立即测试也可手动复制：

```bash
cp /d/ghostty-blackhole-main-main/shaders/frag_desktop_header.glsl /d/ghostty-blackhole-main-main/build/shaders/frag_desktop_header.glsl
```

- [ ] **Step 3: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。shader 编译错误会记录在 `blackhole_debug.txt`。

---

## Task 5: Shader 运行时替换

**Files:**
- Modify: `src/main.cpp:303-308` (buildFragmentShader 中的 iTime/DEMO_GROW_SEC 替换)

- [ ] **Step 1: 修改生长表达式替换**

打开 [src/main.cpp](src/main.cpp)，定位到第 303-308 行。当前是：

```cpp
// Remove time wrapping from hole size: grow to full and stay there
{
    size_t lp = body.find("mod(iTime, DEMO_SEC) / DEMO_GROW_SEC");
    if (lp != std::string::npos)
        body.replace(lp, 36, "iTime / DEMO_GROW_SEC");
}
```

替换为：

```cpp
// Remove time wrapping from hole size: grow to full and stay there
// uFixedSize=1 → use uFixedLevel directly; uFixedSize=0 → time-based growth
{
    size_t lp = body.find("mod(iTime, DEMO_SEC) / DEMO_GROW_SEC");
    if (lp != std::string::npos)
        body.replace(lp, 36, "(uFixedSize > 0 ? uFixedLevel : min(iTime / DEMO_GROW_SEC, 1.0))");
}
```

- [ ] **Step 2: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。运行后检查 `blackhole_debug.txt`，应有 `[OK] Shader program created`，无 `[SHADER_ERROR]`。

---

## Task 6: Uniform 上传

**Files:**
- Modify: `src/main.cpp:900,1009,1141` (uniform location 获取 + 两处渲染循环上传)

- [ ] **Step 1: 添加 uniform location 变量**

打开 [src/main.cpp](src/main.cpp)，定位到第 900 行：

```cpp
GLint locBorn   = gl_GetUniformLocation(program, "uBornProgress");
```

在该行之后插入：

```cpp
GLint locFixedSz  = gl_GetUniformLocation(program, "uFixedSize");
GLint locFixedLvl = gl_GetUniformLocation(program, "uFixedLevel");
```

- [ ] **Step 2: 在第一处渲染上传（预热帧，约 1009 行）添加上传**

定位到第 1009 行：

```cpp
gl_Uniform1f(locPresetOff, randPresetOff);
```

在该行之前插入：

```cpp
gl_Uniform1i(locFixedSz, cfg.fixedSize ? 1 : 0);
gl_Uniform1f(locFixedLvl, cfg.fixedLevel);
```

- [ ] **Step 3: 在主渲染循环上传（约 1141 行）添加上传**

定位到第 1141 行：

```cpp
gl_Uniform1f(locPresetOff, randPresetOff);
```

在该行之前插入：

```cpp
gl_Uniform1i(locFixedSz, cfg.fixedSize ? 1 : 0);
gl_Uniform1f(locFixedLvl, cfg.fixedLevel);
```

- [ ] **Step 4: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。

---

## Task 7: 端到端验证

**Files:**
- None (运行时验证)

- [ ] **Step 1: 启动配置面板，验证 UI**

```powershell
build\blackhole.exe
```

Expected:
- 配置面板左栏"开机自启"下方出现"固定大小"复选框
- 勾选后出现"大小"滑块，范围 10%–100%
- 取消勾选后滑块消失

- [ ] **Step 2: 验证"固定大小"行为**

在配置面板：
1. 勾选"固定大小"
2. 滑块拉到 50%
3. 模式选"始终显示"
4. 保存配置 → 关闭面板

观察渲染窗口：
- 黑洞立即出现为中等大小（约 50% 的完整尺寸），**不再有从小到大的生长动画**
- 大小保持不变，不会随时间增长

- [ ] **Step 3: 验证"正常生长"行为**

在配置面板：
1. 取消勾选"固定大小"
2. 模式选"始终显示"
3. 保存配置 → 关闭面板

观察渲染窗口：
- 黑洞从 0 开始，40 秒内逐渐长大到完整尺寸（与改动前行为一致）

- [ ] **Step 4: 验证配置持久化**

在配置面板：
1. 勾选"固定大小"，滑块拉到 75%
2. 点击"保存配置"
3. 关闭面板
4. 重新打开 `build\blackhole.exe`

Expected: 复选框仍勾选，滑块仍为 75%。

- [ ] **Step 5: 验证向后兼容（旧 6 字段配置文件）**

手动创建一个旧格式配置文件（仅 6 字段，模拟 v4 早期版本）：

```bash
echo "# Blackhole Presets v4" > /d/ghostty-blackhole-main-main/blackhole_presets.txt
echo "0 300 5.250 1 0 0" >> /d/ghostty-blackhole-main-main/blackhole_presets.txt
echo "8" >> /d/ghostty-blackhole-main-main/blackhole_presets.txt
# 后续 8 个预设行可从备份复制或用默认
```

启动 `build\blackhole.exe`：
- 配置应成功加载（不崩溃）
- "固定大小"复选框默认未勾选（旧文件无此字段 → 默认 false）

清理：测试完成后，从配置面板"恢复默认"+ "保存配置"恢复正常的 8 字段配置。

---

## Self-Review

**Spec coverage:**
- ✅ 配置数据结构（Task 1）
- ✅ 配置面板 UI（Task 3）
- ✅ 配置文件持久化 + 向后兼容（Task 2）
- ✅ Shader uniform 声明（Task 4）
- ✅ Shader 运行时替换（Task 5）
- ✅ Uniform 上传到渲染循环（Task 6，两处：预热帧 + 主循环）
- ✅ 端到端验证（Task 7，含 UI、固定行为、生长行为、持久化、向后兼容）

**Placeholder scan:** 无 TBD/TODO，所有步骤含具体代码或命令。

**Type consistency:**
- `fixedSize` (bool) / `fixedLevel` (float) 在 gui_config.h、gui_config.cpp、main.cpp 中一致
- `uFixedSize` (int) / `uFixedLevel` (float) 在 frag_desktop_header.glsl、main.cpp 替换表达式、uniform 上传中一致
- `locFixedSz` (GLint) / `locFixedLvl` (GLint) 命名一致

无问题。
