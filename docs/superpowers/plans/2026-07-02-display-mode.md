# 显示器模式选择 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 让黑洞能在用户选择的显示器范围内活动（主屏 / 副屏 / 主+副穿梭），且 shader 漫游范围覆盖整个所选区域而非右上半区。

**Architecture:** 新增 monitors 模块枚举显示器。`Win32GL_Init` / `WGC_Init` / `DXGI_Init` 接受 HMONITOR 参数。跨屏模式下创建两个捕获器实例，每帧分别上传到 GL 纹理的对应子区域。shader `center` 范围扩到 `[0,1]`，`reach` 从 30% 涨到 100%。

**Tech Stack:** C++17, Win32 (`EnumDisplayMonitors`), OpenGL 3.3, GLSL, ImGui, WGC, DXGI Desktop Duplication, MinGW-w64/MSYS2 UCRT64。无测试框架——用构建成功 + 运行时视觉验证替代单元测试。

**Note:** 本仓库无 git 仓库（`.git` 不存在），跳过 commit 步骤。每步以"构建+运行"作为验证手段。

---

## File Structure

| 文件 | 改动类型 | 责任 |
|------|---------|------|
| `src/monitors.h` | Create | 显示器枚举接口 |
| `src/monitors.cpp` | Create | EnumDisplayMonitors 实现 |
| `src/gui_config.h` | Modify | BlackholeConfig 新增 displayMode 字段 |
| `src/gui_config.cpp` | Modify | UI Combo + 持久化第 10 字段 |
| `src/win32_gl.h` | Modify | Win32GL 新增 targetX/targetY + Init 签名扩展 |
| `src/win32_gl.cpp` | Modify | Init/Show 按目标位置放置窗口 |
| `src/capture_wgc.h` | Modify | WGC_Init 加 HMONITOR 参数 |
| `src/capture_wgc.cpp` | Modify | WGC_Init 用传入 hMon |
| `src/capture_dxgi.h` | Modify | DXGI_Init 加 HMONITOR 参数 |
| `src/capture_dxgi.cpp` | Modify | DXGI_Init 遍历 outputs 找匹配 hMon |
| `src/gl_texture.h` | Modify | 新增 GLTex_UploadRegion |
| `src/gl_texture.cpp` | Modify | UploadRegion 实现子区域上传 |
| `src/main.cpp` | Modify | 显示器选择、双捕获器管理、shader 替换、渲染循环拼接上传 |

---

## Task 1: 显示器枚举模块

**Files:**
- Create: `src/monitors.h`
- Create: `src/monitors.cpp`

- [ ] **Step 1: 创建 monitors.h**

写入 `src/monitors.h`：

```cpp
// monitors.h  显示器枚举与选择
#pragma once
#include <windows.h>
#include <vector>

struct MonitorInfo {
    RECT  rc;          // 虚拟桌面坐标
    bool  isPrimary;   // MONITORINFOF_PRIMARY
    HMONITOR hMon;
};

// 枚举所有显示器，主屏排在最前
std::vector<MonitorInfo> EnumerateMonitors();

// 主屏（isPrimary==true）。若没有则返回第一个。
MonitorInfo GetPrimaryMonitor();

// 副屏（第一个 isPrimary==false）。若没有则 fallback 到主屏。
MonitorInfo GetSecondaryMonitor();
```

- [ ] **Step 2: 创建 monitors.cpp**

写入 `src/monitors.cpp`：

```cpp
// monitors.cpp  EnumDisplayMonitors wrapper
#include "monitors.h"
#include <cstdio>

static BOOL CALLBACK MonitorEnumProc(HMONITOR hMon, HDC hdc, LPRECT rc, LPARAM lParam) {
    auto* list = (std::vector<MonitorInfo>*)lParam;
    MONITORINFO mi = { sizeof(mi) };
    if (GetMonitorInfoW(hMon, &mi)) {
        MonitorInfo info;
        info.rc = mi.rcMonitor;
        info.isPrimary = (mi.dwFlags & MONITORINFOF_PRIMARY) != 0;
        info.hMon = hMon;
        list->push_back(info);
    }
    return TRUE;
}

std::vector<MonitorInfo> EnumerateMonitors() {
    std::vector<MonitorInfo> list;
    EnumDisplayMonitors(nullptr, nullptr, MonitorEnumProc, (LPARAM)&list);
    // 主屏排前
    std::sort(list.begin(), list.end(),
        [](const MonitorInfo& a, const MonitorInfo& b) { return a.isPrimary > b.isPrimary; });
    return list;
}

MonitorInfo GetPrimaryMonitor() {
    auto list = EnumerateMonitors();
    for (auto& m : list) if (m.isPrimary) return m;
    if (!list.empty()) return list[0];
    // 完全无显示器（不可能），返回一个空 fallback
    MonitorInfo fb = {};
    fb.hMon = MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
    MONITORINFO mi = { sizeof(mi) };
    GetMonitorInfoW(fb.hMon, &mi);
    fb.rc = mi.rcMonitor;
    fb.isPrimary = true;
    return fb;
}

MonitorInfo GetSecondaryMonitor() {
    auto list = EnumerateMonitors();
    for (auto& m : list) if (!m.isPrimary) return m;
    // 没有副屏，fallback 到主屏
    fprintf(stderr, "[Monitors] No secondary monitor, fallback to primary\n");
    return GetPrimaryMonitor();
}
```

- [ ] **Step 3: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。`monitors.cpp` 还没被任何文件 include，但作为独立 cpp 编译时会因为没人引用它而被忽略（也可以正常编译）。如果链接器抱怨"未使用"，那是正常的。

---

## Task 2: 配置字段 + UI + 持久化

**Files:**
- Modify: `src/gui_config.h` (BlackholeConfig)
- Modify: `src/gui_config.cpp` (UI Combo + save/load)

- [ ] **Step 1: gui_config.h 加 displayMode 字段**

打开 [src/gui_config.h](src/gui_config.h)，在 `int captureMode = -1;` 之后插入：

```cpp
    int   captureMode     = -1;    // -1=自动检测, 0=WGC, 1=DXGI
    int   displayMode     = 0;     // 0=主屏, 1=副屏, 2=主+副穿梭
```

- [ ] **Step 2: gui_config.cpp save 行扩展**

打开 [src/gui_config.cpp](src/gui_config.cpp)，定位到 `SavePresetsToFile` 里写第二行的 fprintf：

```cpp
fprintf(f, "%d %d %.3f %d %d %d %d %.3f %d\n", cfg.mode, cfg.idleSec, cfg.slotSec, cfg.playMode, (int)cfg.videoAsIdle, (int)cfg.autoStart, (int)cfg.fixedSize, cfg.fixedLevel, cfg.captureMode);
```

替换为：

```cpp
fprintf(f, "%d %d %.3f %d %d %d %d %.3f %d %d\n", cfg.mode, cfg.idleSec, cfg.slotSec, cfg.playMode, (int)cfg.videoAsIdle, (int)cfg.autoStart, (int)cfg.fixedSize, cfg.fixedLevel, cfg.captureMode, cfg.displayMode);
```

- [ ] **Step 3: gui_config.cpp load 行扩展**

定位到 `LoadPresetsFromFile` 里的 sscanf 块：

```cpp
int mode=1, idle=300, pmode=1, vidAsIdle=0, autoSt=0, fixedSz=0, capMode=-1; float ss=5.25f, fixedLvl=1.0f;
int nf = sscanf(line, "%d %d %f %d %d %d %d %f %d", &mode, &idle, &ss, &pmode, &vidAsIdle, &autoSt, &fixedSz, &fixedLvl, &capMode);
if (nf >= 3) {
    cfg.mode = mode; cfg.idleSec = idle; cfg.slotSec = ss; cfg.playMode = pmode;
    cfg.videoAsIdle = (nf >= 5) ? (bool)vidAsIdle : false;
    cfg.autoStart = (nf >= 6) ? (bool)autoSt : false;
    cfg.fixedSize = (nf >= 7) ? (bool)fixedSz : false;
    cfg.fixedLevel = (nf >= 8) ? fixedLvl : 1.0f;
    cfg.captureMode = (nf >= 9) ? capMode : -1;
    if (!fgets(line, sizeof(line), f)) { fclose(f); return false; }
} else {
    cfg.mode = 1; cfg.idleSec = 300; cfg.slotSec = 5.25f; cfg.playMode = 1;
    cfg.videoAsIdle = false; cfg.autoStart = false;
    cfg.fixedSize = false; cfg.fixedLevel = 1.0f; cfg.captureMode = -1;
}
```

替换为：

```cpp
int mode=1, idle=300, pmode=1, vidAsIdle=0, autoSt=0, fixedSz=0, capMode=-1, dispMode=0; float ss=5.25f, fixedLvl=1.0f;
int nf = sscanf(line, "%d %d %f %d %d %d %d %f %d %d", &mode, &idle, &ss, &pmode, &vidAsIdle, &autoSt, &fixedSz, &fixedLvl, &capMode, &dispMode);
if (nf >= 3) {
    cfg.mode = mode; cfg.idleSec = idle; cfg.slotSec = ss; cfg.playMode = pmode;
    cfg.videoAsIdle = (nf >= 5) ? (bool)vidAsIdle : false;
    cfg.autoStart = (nf >= 6) ? (bool)autoSt : false;
    cfg.fixedSize = (nf >= 7) ? (bool)fixedSz : false;
    cfg.fixedLevel = (nf >= 8) ? fixedLvl : 1.0f;
    cfg.captureMode = (nf >= 9) ? capMode : -1;
    cfg.displayMode = (nf >= 10) ? dispMode : 0;
    if (!fgets(line, sizeof(line), f)) { fclose(f); return false; }
} else {
    cfg.mode = 1; cfg.idleSec = 300; cfg.slotSec = 5.25f; cfg.playMode = 1;
    cfg.videoAsIdle = false; cfg.autoStart = false;
    cfg.fixedSize = false; cfg.fixedLevel = 1.0f; cfg.captureMode = -1; cfg.displayMode = 0;
}
```

- [ ] **Step 4: UI 加 Combo**

定位到"捕获方式"Combo 代码：

```cpp
const char* captureModes[] = { "自动检测", "WGC (Win11 22H2+)", "DXGI (兼容 Win10)" };
ImGui::Combo("捕获方式", &cfg.captureMode, captureModes, 3);
```

在它下方插入：

```cpp
const char* displayModes[] = { "主屏", "副屏", "主+副穿梭" };
ImGui::Combo("显示器模式", &cfg.displayMode, displayModes, 3);
```

- [ ] **Step 5: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。

---

## Task 3: Win32GL 窗口位置参数化

**Files:**
- Modify: `src/win32_gl.h`
- Modify: `src/win32_gl.cpp`

- [ ] **Step 1: win32_gl.h 加 targetX/targetY + 扩展 Init 签名**

打开 [src/win32_gl.h](src/win32_gl.h)，在 `Win32GL` 结构里 `capFullH` 之后添加：

```cpp
    int    capFullH = 0;  // 全屏分辨率
    int    targetX  = 0;  // 窗口目标位置（Show 时用）
    int    targetY  = 0;  // 窗口目标位置（Show 时用）
```

把 `bool Win32GL_Init(Win32GL& wgl, const char* title, int width, int height);` 改为：

```cpp
bool Win32GL_Init(Win32GL& wgl, const char* title, int x, int y, int width, int height);
```

- [ ] **Step 2: win32_gl.cpp Init 实现**

打开 [src/win32_gl.cpp](src/win32_gl.cpp)，把 `bool Win32GL_Init(Win32GL& wgl, const char* title, int width, int height) {` 改为：

```cpp
bool Win32GL_Init(Win32GL& wgl, const char* title, int x, int y, int width, int height) {
```

在 Init 函数开头（`wgl.active = false;` 之后），添加：

```cpp
    wgl.targetX = x;
    wgl.targetY = y;
```

把"获取主显示器真实分辨率"那段（约第 74-86 行）：

```cpp
    // 获取主显示器真实分辨率
    HMONITOR hMon = MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
    MONITORINFO mi = { sizeof(mi) };
    GetMonitorInfoW(hMon, &mi);
    wgl.capFullW = mi.rcMonitor.right - mi.rcMonitor.left;
    wgl.capFullH = mi.rcMonitor.bottom - mi.rcMonitor.top;

    if (width <= 0 || height <= 0) {
        width  = wgl.capFullW;
        height = wgl.capFullH;
    }
    wgl.capOffX = 0;
    wgl.capOffY = 0;
    wgl.width   = width;
    wgl.height  = height;
```

改为（保留 capFullW/H 用于其他用途，但 width/height 优先用传入值）：

```cpp
    // 获取主显示器真实分辨率（保留 capFullW/H 作为参考）
    HMONITOR hMon = MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
    MONITORINFO mi = { sizeof(mi) };
    GetMonitorInfoW(hMon, &mi);
    wgl.capFullW = mi.rcMonitor.right - mi.rcMonitor.left;
    wgl.capFullH = mi.rcMonitor.bottom - mi.rcMonitor.top;

    // width/height <= 0 时 fallback 到主屏尺寸
    if (width <= 0 || height <= 0) {
        width  = wgl.capFullW;
        height = wgl.capFullH;
    }
    wgl.width   = width;
    wgl.height  = height;
```

- [ ] **Step 3: win32_gl.cpp Show 改用 targetX/targetY**

定位到 `Win32GL_Show`（约第 316 行），把：

```cpp
void Win32GL_Show(Win32GL& wgl) {
    if (!wgl.active || !wgl.hwnd) return;
    
    // 将窗口从屏幕外移回屏幕左上角，显式设置全屏大小
    SetWindowPos(wgl.hwnd, HWND_TOPMOST, 0, 0, wgl.width, wgl.height,
                 SWP_NOACTIVATE | SWP_NOSENDCHANGING);
    
    // 显示窗口
    ShowWindow(wgl.hwnd, SW_SHOWNOACTIVATE);
    
    // 再次确保位置、大小和置顶
    SetWindowPos(wgl.hwnd, HWND_TOPMOST, 0, 0, wgl.width, wgl.height,
                 SWP_NOACTIVATE | SWP_SHOWWINDOW);
```

改为：

```cpp
void Win32GL_Show(Win32GL& wgl) {
    if (!wgl.active || !wgl.hwnd) return;
    
    // 将窗口从屏幕外移回目标位置（主屏/副屏/虚拟桌面左上角）
    SetWindowPos(wgl.hwnd, HWND_TOPMOST, wgl.targetX, wgl.targetY, wgl.width, wgl.height,
                 SWP_NOACTIVATE | SWP_NOSENDCHANGING);
    
    // 显示窗口
    ShowWindow(wgl.hwnd, SW_SHOWNOACTIVATE);
    
    // 再次确保位置、大小和置顶
    SetWindowPos(wgl.hwnd, HWND_TOPMOST, wgl.targetX, wgl.targetY, wgl.width, wgl.height,
                 SWP_NOACTIVATE | SWP_SHOWWINDOW);
```

- [ ] **Step 4: 更新 main.cpp 的 Win32GL_Init 调用**

打开 [src/main.cpp](src/main.cpp)，定位到 `Win32GL_Init(wgl, winTitle, 0, 0)` 调用（约第 815 行附近）。先临时改为传 0,0,0,0（下一步 Task 5 会改为真实坐标）：

```cpp
if (!Win32GL_Init(wgl, winTitle, 0, 0, 0, 0)) {
```

- [ ] **Step 5: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。运行行为暂时和之前一致（窗口在 0,0）。

---

## Task 4: WGC/DXGI 捕获器接受 HMONITOR 参数

**Files:**
- Modify: `src/capture_wgc.h` / `src/capture_wgc.cpp`
- Modify: `src/capture_dxgi.h` / `src/capture_dxgi.cpp`

- [ ] **Step 1: capture_wgc.h 改 WGC_Init 签名**

打开 [src/capture_wgc.h](src/capture_wgc.h)，把：

```cpp
bool WGC_Init(WGCCapture& wgc);
```

改为：

```cpp
bool WGC_Init(WGCCapture& wgc, HMONITOR hMon);
```

- [ ] **Step 2: capture_wgc.cpp WGC_Init 用传入 hMon**

打开 [src/capture_wgc.cpp](src/capture_wgc.cpp)，把 `bool WGC_Init(WGCCapture& wgc, HMONITOR hMon) {` 改签名后，定位到第 4 步 `CreateForMonitor`：

```cpp
hr = interop->CreateForMonitor(
    MonitorFromWindow(GetDesktopWindow(), MONITOR_DEFAULTTOPRIMARY),
    __uuidof(IGraphicsCaptureItem),
    (void**)&item);
```

替换为：

```cpp
hr = interop->CreateForMonitor(
    hMon ? hMon : MonitorFromWindow(GetDesktopWindow(), MONITOR_DEFAULTTOPRIMARY),
    __uuidof(IGraphicsCaptureItem),
    (void**)&item);
```

定位到第 7 步"Query monitor size"（约第 238 行）：

```cpp
HMONITOR hMon = MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
MONITORINFO mi = { sizeof(mi) };
GetMonitorInfoW(hMon, &mi);
wgc.width  = mi.rcMonitor.right - mi.rcMonitor.left;
wgc.height = mi.rcMonitor.bottom - mi.rcMonitor.top;
```

替换为（用传入的 hMon，避免局部变量遮蔽参数）：

```cpp
HMONITOR hMonSize = hMon ? hMon : MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
MONITORINFO mi = { sizeof(mi) };
GetMonitorInfoW(hMonSize, &mi);
wgc.width  = mi.rcMonitor.right - mi.rcMonitor.left;
wgc.height = mi.rcMonitor.bottom - mi.rcMonitor.top;
```

- [ ] **Step 3: capture_wgc.cpp WGC_ProbeBorderSupport 用主屏**

`WGC_ProbeBorderSupport` 内部调用 `WGC_Init(probe)` —— 改为 `WGC_Init(probe, nullptr)`（nullptr 触发 fallback，用主屏探测）。

- [ ] **Step 4: capture_dxgi.h 改 DXGI_Init 签名**

打开 [src/capture_dxgi.h](src/capture_dxgi.h)，把：

```cpp
bool DXGI_Init(DXGICapture& dxgi);
```

改为：

```cpp
bool DXGI_Init(DXGICapture& dxgi, HMONITOR hMon);
```

- [ ] **Step 5: capture_dxgi.cpp DXGI_Init 用传入 hMon**

打开 [src/capture_dxgi.cpp](src/capture_dxgi.cpp)，改签名 `bool DXGI_Init(DXGICapture& dxgi, HMONITOR hMon) {`。

把第 8-9 行的尺寸查询：

```cpp
dxgi.width  = GetSystemMetrics(SM_CXSCREEN);
dxgi.height = GetSystemMetrics(SM_CYSCREEN);
```

替换为（用传入 hMon 的真实尺寸）：

```cpp
HMONITOR hMonSize = hMon ? hMon : MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
MONITORINFO mi = { sizeof(mi) };
GetMonitorInfoW(hMonSize, &mi);
dxgi.width  = mi.rcMonitor.right - mi.rcMonitor.left;
dxgi.height = mi.rcMonitor.bottom - mi.rcMonitor.top;
```

把 `EnumOutputs(0, &output)` 那段（约第 33-36 行）替换为遍历查找匹配 hMon 的 output：

```cpp
// 遍历 outputs 找匹配 hMon 的那个
IDXGIOutput* output = nullptr;
bool found = false;
for (UINT i = 0; adapter->EnumOutputs(i, &output) != DXGI_ERROR_NOT_FOUND; i++) {
    DXGI_OUTPUT_DESC desc;
    if (SUCCEEDED(output->GetDesc(&desc)) && desc.Monitor == hMon) {
        found = true;
        break;
    }
    output->Release();
    output = nullptr;
}
adapter->Release();
if (!found || !output) { DXGI_Release(dxgi); return false; }
```

注意：如果传入 `hMon == nullptr`，需要 fallback。在函数开头加：

```cpp
if (!hMon) hMon = MonitorFromWindow(nullptr, MONITOR_DEFAULTTOPRIMARY);
```

放在签名行后第一句。

- [ ] **Step 6: main.cpp 更新调用**

打开 [src/main.cpp](src/main.cpp)，把所有 `WGC_Init(wgc)` 改为 `WGC_Init(wgc, nullptr)`，`DXGI_Init(dxgi)` 改为 `DXGI_Init(dxgi, nullptr)`（Task 6 会改为传真实 hMon）。

也要改 `WGC_ProbeBorderSupport()` 内部对 `WGC_Init(probe)` 的调用 → `WGC_Init(probe, nullptr)`。

- [ ] **Step 7: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。运行行为不变（fallback 都用主屏）。

---

## Task 5: GL 纹理子区域上传

**Files:**
- Modify: `src/gl_texture.h`
- Modify: `src/gl_texture.cpp`

- [ ] **Step 1: gl_texture.h 加 UploadRegion 声明**

打开 [src/gl_texture.h](src/gl_texture.h)，在 `void GLTex_Upload(GLTextureUpload& gt, const void* data, int stride);` 后添加：

```cpp
// 上传到 GL 纹理的子区域（用于跨屏拼接）
void GLTex_UploadRegion(GLTextureUpload& gt, const void* data, int stride,
                        int dstX, int dstY, int regionW, int regionH);
```

- [ ] **Step 2: gl_texture.cpp 实现 UploadRegion**

打开 [src/gl_texture.cpp](src/gl_texture.cpp)，在 `GLTex_Upload` 函数后添加：

```cpp
void GLTex_UploadRegion(GLTextureUpload& gt, const void* data, int stride,
                        int dstX, int dstY, int regionW, int regionH) {
    if (!gt.active || !data || regionW <= 0 || regionH <= 0) return;

    glBindTexture(GL_TEXTURE_2D, gt.tex);

    if (stride == regionW * 4) {
        glTexSubImage2D(GL_TEXTURE_2D, 0, dstX, dstY, regionW, regionH,
                        GL_BGRA_EXT, GL_UNSIGNED_BYTE, data);
    } else {
        glPixelStorei(0x0CF2 /* GL_UNPACK_ROW_LENGTH */, stride / 4);
        glTexSubImage2D(GL_TEXTURE_2D, 0, dstX, dstY, regionW, regionH,
                        GL_BGRA_EXT, GL_UNSIGNED_BYTE, data);
        glPixelStorei(0x0CF2 /* GL_UNPACK_ROW_LENGTH */, 0);
    }

    glBindTexture(GL_TEXTURE_2D, 0);
}
```

- [ ] **Step 3: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。

---

## Task 6: main.cpp 整合 — 显示器选择 + 双捕获器

**Files:**
- Modify: `src/main.cpp`

这是最大的一个任务。把它分几个子步骤。

- [ ] **Step 1: include monitors.h**

打开 [src/main.cpp](src/main.cpp)，在 `#include "capture_dxgi.h"` 之后添加：

```cpp
#include "monitors.h"
```

- [ ] **Step 2: 算目标窗口位置/大小 + Win32GL_Init 调用**

定位到 `// ---- Create fullscreen black hole window via Win32 + WGL ----`（约第 815 行附近，`char winTitle[64]; snprintf...` 那段）。在 `Win32GL wgl;` 声明前插入显示器选择逻辑：

```cpp
    // ---- 显示器选择 ----
    MonitorInfo monPrimary = GetPrimaryMonitor();
    MonitorInfo monSecondary = GetSecondaryMonitor();
    bool hasSecondary = (monSecondary.hMon != monPrimary.hMon);

    int winX, winY, winW, winH;
    if (cfg.displayMode == 0) {
        // 主屏
        winX = monPrimary.rc.left; winY = monPrimary.rc.top;
        winW = monPrimary.rc.right - monPrimary.rc.left;
        winH = monPrimary.rc.bottom - monPrimary.rc.top;
    } else if (cfg.displayMode == 1) {
        // 副屏（无副屏则 fallback 到主屏）
        winX = monSecondary.rc.left; winY = monSecondary.rc.top;
        winW = monSecondary.rc.right - monSecondary.rc.left;
        winH = monSecondary.rc.bottom - monSecondary.rc.top;
    } else {
        // 主+副穿梭（虚拟桌面）
        winX = GetSystemMetrics(SM_XVIRTUALSCREEN);
        winY = GetSystemMetrics(SM_YVIRTUALSCREEN);
        winW = GetSystemMetrics(SM_CXVIRTUALSCREEN);
        winH = GetSystemMetrics(SM_CYVIRTUALSCREEN);
        if (!hasSecondary) {
            // 没有副屏，跨屏模式退化为单屏
            if (debugLog) { fprintf(debugLog, "[WARN] No secondary monitor, cross-screen mode fallback to primary\n"); fflush(debugLog); }
            winX = monPrimary.rc.left; winY = monPrimary.rc.top;
            winW = monPrimary.rc.right - monPrimary.rc.left;
            winH = monPrimary.rc.bottom - monPrimary.rc.top;
        }
    }
    if (debugLog) { fprintf(debugLog, "[Init] displayMode=%d window=%dx%d @(%d,%d)\n", cfg.displayMode, winW, winH, winX, winY); fflush(debugLog); }
```

把 `if (!Win32GL_Init(wgl, winTitle, 0, 0, 0, 0)) {` 改为：

```cpp
    if (!Win32GL_Init(wgl, winTitle, winX, winY, winW, winH)) {
```

- [ ] **Step 3: 捕获器多实例化（跨屏模式起两个）**

定位到 `// ---- Capture: auto-detect border support, allow manual override ----`（约第 821 行附近，Task 6 Step 2 改过 captureMode 的那段）。把整段捕获器初始化逻辑替换为支持双实例：

```cpp
    // ---- Capture: auto-detect border support, allow manual override ----
    // captureMode: -1=auto, 0=WGC, 1=DXGI
    // displayMode 2 (跨屏) 时两个捕获器都建，其余只建主屏一个
    WGCCapture wgcPri, wgcSec; DXGICapture dxgiPri, dxgiSec;
    bool useWGC = false;
    if (cfg.captureMode == 0) {
        useWGC = true;
    } else if (cfg.captureMode == 1) {
        useWGC = false;
    } else {
        if (debugLog) { fprintf(debugLog, "[Init] Auto-detecting capture backend...\n"); fflush(debugLog); }
        useWGC = WGC_ProbeBorderSupport();
        if (debugLog) { fprintf(debugLog, "[Init] Auto-detect result: useWGC=%d\n", (int)useWGC); fflush(debugLog); }
    }

    bool crossScreen = (cfg.displayMode == 2) && hasSecondary;
    HMONITOR hMonPri = monPrimary.hMon;
    HMONITOR hMonSec = monSecondary.hMon;

    int capW=0, capH=0; bool capOk;
    if (useWGC) {
        if (debugLog) { fprintf(debugLog, "[Init] Initializing WGC primary...\n"); fflush(debugLog); }
        capOk = WGC_Init(wgcPri, hMonPri); capW=wgcPri.width; capH=wgcPri.height;
        if (!capOk) {
            if (debugLog) { fprintf(debugLog, "[FAIL] WGC_Init primary failed!\n"); fclose(debugLog); }
            Win32GL_Shutdown(wgl); return 1;
        }
        if (crossScreen) {
            if (debugLog) { fprintf(debugLog, "[Init] Initializing WGC secondary...\n"); fflush(debugLog); }
            if (!WGC_Init(wgcSec, hMonSec)) {
                if (debugLog) { fprintf(debugLog, "[WARN] WGC secondary failed, falling back to primary-only\n"); fflush(debugLog); }
                crossScreen = false;
            }
        }
    } else {
        if (debugLog) { fprintf(debugLog, "[Init] Initializing DXGI primary...\n"); fflush(debugLog); }
        capOk = DXGI_Init(dxgiPri, hMonPri); capW=dxgiPri.width; capH=dxgiPri.height;
        if (!capOk) {
            if (debugLog) { fprintf(debugLog, "[FAIL] DXGI_Init primary failed!\n"); fclose(debugLog); }
            Win32GL_Shutdown(wgl); return 1;
        }
        if (crossScreen) {
            if (debugLog) { fprintf(debugLog, "[Init] Initializing DXGI secondary...\n"); fflush(debugLog); }
            if (!DXGI_Init(dxgiSec, hMonSec)) {
                if (debugLog) { fprintf(debugLog, "[WARN] DXGI secondary failed, falling back to primary-only\n"); fflush(debugLog); }
                crossScreen = false;
            }
        }
    }
    if (debugLog) { fprintf(debugLog, "[OK] Primary capture: %dx%d, crossScreen=%d\n", capW, capH, (int)crossScreen); fflush(debugLog); }
```

- [ ] **Step 4: GL 纹理用窗口尺寸（跨屏时是虚拟桌面尺寸）**

定位到 `GLTextureUpload glTex;` 创建处，把：

```cpp
if (!GLTex_Init(glTex, capW, capH)) {
```

改为：

```cpp
if (!GLTex_Init(glTex, wgl.width, wgl.height)) {
```

（跨屏模式下 `wgl.width/height` 是虚拟桌面尺寸，单屏模式下是单屏尺寸。捕获器自身的 `capW/capH` 始终是单屏尺寸，不再用于 GL 纹理。）

- [ ] **Step 5: 预热循环改为支持双捕获器**

定位到 `// ---- 预热捕获并获取多帧确保稳定 ----`（约第 935 行附近）。把整个预热 while 循环替换为支持双捕获器的版本：

```cpp
    // ---- 预热捕获并获取多帧确保稳定 ----
    if (debugLog) { fprintf(debugLog, "[Init] Warming up %s capture...\n", useWGC ? "WGC" : "DXGI"); fflush(debugLog); }
    int stableFrames = 0;
    const int requiredStableFrames = 5;
    int warmupAttempts = 0;
    const int maxWarmupAttempts = 300;  // 跨屏可能要更久

    while (stableFrames < requiredStableFrames && warmupAttempts < maxWarmupAttempts) {
        // 主屏帧
        ID3D11Texture2D* framePri = useWGC ? WGC_GetFrame(wgcPri) : DXGI_GetFrame(dxgiPri);
        if (framePri) {
            D3D11_TEXTURE2D_DESC desc; framePri->GetDesc(&desc);
            int fw = (int)desc.Width, fh = (int)desc.Height;
            // 主屏区域在 GL 纹理中的偏移
            int dstX = monPrimary.rc.left - winX;
            int dstY = monPrimary.rc.top - winY;
            D3D11_MAPPED_SUBRESOURCE mapped;
            if (useWGC ? WGC_CopyToStaging(wgcPri, framePri, mapped) : DXGI_CopyToStaging(dxgiPri, framePri, mapped)) {
                if (fw == capW && fh == capH) {
                    GLTex_UploadRegion(glTex, mapped.pData, (int)mapped.RowPitch, dstX, dstY, fw, fh);
                    stableFrames++;
                }
                if (useWGC) WGC_UnmapStaging(wgcPri); else DXGI_UnmapStaging(dxgiPri);
            }
            framePri->Release();
            if (!useWGC) DXGI_ReleaseFrame(dxgiPri);
        }
        // 副屏帧（仅跨屏模式）
        if (crossScreen) {
            ID3D11Texture2D* frameSec = useWGC ? WGC_GetFrame(wgcSec) : DXGI_GetFrame(dxgiSec);
            if (frameSec) {
                D3D11_TEXTURE2D_DESC desc; frameSec->GetDesc(&desc);
                int fw = (int)desc.Width, fh = (int)desc.Height;
                int dstX = monSecondary.rc.left - winX;
                int dstY = monSecondary.rc.top - winY;
                D3D11_MAPPED_SUBRESOURCE mapped;
                if (useWGC ? WGC_CopyToStaging(wgcSec, frameSec, mapped) : DXGI_CopyToStaging(dxgiSec, frameSec, mapped)) {
                    if (fw == (monSecondary.rc.right - monSecondary.rc.left) &&
                        fh == (monSecondary.rc.bottom - monSecondary.rc.top)) {
                        GLTex_UploadRegion(glTex, mapped.pData, (int)mapped.RowPitch, dstX, dstY, fw, fh);
                    }
                    if (useWGC) WGC_UnmapStaging(wgcSec); else DXGI_UnmapStaging(dxgiSec);
                }
                frameSec->Release();
                if (!useWGC) DXGI_ReleaseFrame(dxgiSec);
            }
        }
        if (!framePri && !crossScreen) Sleep(16);
        warmupAttempts++;
        Win32GL_PollEvents(wgl);
    }

    if (stableFrames >= requiredStableFrames) {
        if (debugLog) { fprintf(debugLog, "[OK] %s warmup complete: %d frames\n", useWGC ? "WGC" : "DXGI", stableFrames); fflush(debugLog); }
    } else {
        if (debugLog) { fprintf(debugLog, "[WARN] Only %d frames after %d attempts\n", stableFrames, warmupAttempts); fflush(debugLog); }
    }
```

注意：`framePri` 变量在 if 作用域外，所以"if (!framePri && !crossScreen)"那行可能引用未声明变量。修正：把 `ID3D11Texture2D* framePri = ...` 提到 while 循环开头声明，或把 Sleep 条件改为更简单的形式。实际写入时用：

```cpp
        bool gotPri = false;
        ID3D11Texture2D* framePri = useWGC ? WGC_GetFrame(wgcPri) : DXGI_GetFrame(dxgiPri);
        if (framePri) { gotPri = true; ... }
        ...
        if (!gotPri && !crossScreen) Sleep(16);
```

- [ ] **Step 6: 主渲染循环改为支持双捕获器拼接上传**

定位到主渲染循环 `// 退出时跳过捕获，避免卡顿`（约第 1056 行附近，`if (!exiting) {` 那段）。把整段单捕获器取帧上传逻辑替换为双捕获器拼接版本：

```cpp
        // 退出时跳过捕获，避免卡顿
        if (!exiting) {
            // 主屏帧
            if (!useWGC) DXGI_ReleaseFrame(dxgiPri);
            ID3D11Texture2D* framePri = useWGC ? WGC_GetFrame(wgcPri) : DXGI_GetFrame(dxgiPri);
            if (framePri) {
                D3D11_TEXTURE2D_DESC desc; framePri->GetDesc(&desc);
                int fw=(int)desc.Width, fh=(int)desc.Height;
                int dstX = monPrimary.rc.left - winX;
                int dstY = monPrimary.rc.top - winY;
                D3D11_MAPPED_SUBRESOURCE mapped;
                if (useWGC ? WGC_CopyToStaging(wgcPri, framePri, mapped) : DXGI_CopyToStaging(dxgiPri, framePri, mapped)) {
                    GLTex_UploadRegion(glTex, mapped.pData, (int)mapped.RowPitch, dstX, dstY, fw, fh);
                    if (useWGC) WGC_UnmapStaging(wgcPri); else DXGI_UnmapStaging(dxgiPri);
                }
                framePri->Release();
            }
            // 副屏帧（仅跨屏模式）
            if (crossScreen) {
                if (!useWGC) DXGI_ReleaseFrame(dxgiSec);
                ID3D11Texture2D* frameSec = useWGC ? WGC_GetFrame(wgcSec) : DXGI_GetFrame(dxgiSec);
                if (frameSec) {
                    D3D11_TEXTURE2D_DESC desc; frameSec->GetDesc(&desc);
                    int fw=(int)desc.Width, fh=(int)desc.Height;
                    int dstX = monSecondary.rc.left - winX;
                    int dstY = monSecondary.rc.top - winY;
                    D3D11_MAPPED_SUBRESOURCE mapped;
                    if (useWGC ? WGC_CopyToStaging(wgcSec, frameSec, mapped) : DXGI_CopyToStaging(dxgiSec, frameSec, mapped)) {
                        GLTex_UploadRegion(glTex, mapped.pData, (int)mapped.RowPitch, dstX, dstY, fw, fh);
                        if (useWGC) WGC_UnmapStaging(wgcSec); else DXGI_UnmapStaging(dxgiSec);
                    }
                    frameSec->Release();
                }
            }
        }
```

- [ ] **Step 7: 退出时释放双捕获器**

定位到 `if (useWGC) WGC_Release(wgc); else DXGI_Release(dxgi);`（约第 1168 行附近）。改为：

```cpp
    if (useWGC) { WGC_Release(wgcPri); if (crossScreen) WGC_Release(wgcSec); }
    else { DXGI_Release(dxgiPri); if (crossScreen) DXGI_Release(dxgiSec); }
```

- [ ] **Step 8: 验证编译**

```powershell
powershell -File build_blackhole.ps1
```

Expected: `BUILD SUCCESS`。如果有编译错误，按错误信息修复变量名/作用域问题（特别是 Task 6 Step 5 提到的 `framePri` 作用域问题）。

- [ ] **Step 9: 运行时验证（单屏主屏模式，displayMode=0）**

```bash
rm -f blackhole_debug.txt
./build/blackhole.exe --render 2>&1 &
sleep 8
cmd.exe //c "taskkill /f /im blackhole.exe" 2>&1 | head -2
sleep 1
grep -E "displayMode|Primary capture|warmup complete|WGC initialized|DXGI initialized" blackhole_debug.txt
```

Expected：看到 `displayMode=0` 和 `Primary capture: ...` 日志。黑洞应该在主屏上出现。

---

## Task 7: Shader 移动范围扩展

**Files:**
- Modify: `src/main.cpp` (buildFragmentShader)

- [ ] **Step 1: 替换 fullLo/fullHi 把 0.5 改为 0/1**

打开 [src/main.cpp](src/main.cpp)，定位到 `buildFragmentShader` 函数。在 `// Apply uBornProgress to sz for smooth hole birth/die` 替换块之后，添加新的替换块：

```cpp
    // ---- 扩大黑洞移动范围：让 center 覆盖整窗口 [0,1] 而非右上半区 ----
    {
        // fullLo = vec2(min(xPad, 0.5), marg) → vec2(xPad, marg)
        size_t p = body.find("vec2  fullLo = vec2(min(xPad, 0.5), marg);");
        if (p != std::string::npos) {
            body.replace(p, 38, "vec2  fullLo = vec2(xPad, marg);");
        }
        // fullHi = vec2(max(0.5, 1.0 - xPad), ...) → vec2(1.0 - xPad, ...)
        p = body.find("vec2  fullHi = vec2(max(0.5, 1.0 - xPad),");
        if (p != std::string::npos) {
            body.replace(p, 41, "vec2  fullHi = vec2(1.0 - xPad,");
        }
    }
```

注意：原始 GLSL 在 [blackhole.glsl:386-387](blackhole.glsl#L386-L387)，用 `grep -n "fullLo\|fullHi" blackhole.glsl` 确认精确字符串（含空格数量）后再写入匹配模式。如果 grep 显示字符串与我写的不完全一致，按实际调整。

- [ ] **Step 2: 替换 reach 起始值 0.06 → 0.30**

继续在 `buildFragmentShader`，添加替换：

```cpp
    // ---- reach 起始值从 0.06 提到 0.30，让黑洞出生就在 30% 区域漫游 ----
    {
        size_t p = body.find("float reach  = mix(0.06, max(TOKEN_REACH, 0.06), g);");
        if (p != std::string::npos) {
            body.replace(p, 47, "float reach  = mix(0.30, max(TOKEN_REACH, 1.0), g);");
        }
    }
```

注意：reach 终值也从 `TOKEN_REACH(0.4)` 改为 `1.0`（最终覆盖全屏）。先用 `grep -n "float reach" blackhole.glsl` 确认精确字符串。

- [ ] **Step 3: 验证 shader 替换生效**

```powershell
powershell -File build_blackhole.ps1
rm -f blackhole_debug.txt
./build/blackhole.exe --render 2>&1 &
sleep 6
cmd.exe //c "taskkill /f /im blackhole.exe" 2>&1 | head -2
grep -E "SHADER_ERROR|FAIL.*Shader|Program linked|Ready, entering" blackhole_debug.txt
```

Expected：无 `[SHADER_ERROR]`（除已知的 `gl_FragColor deprecated` 警告），有 `[OK] Program linked` 和 `Ready, entering main loop`。

- [ ] **Step 4: 视觉验证**

运行 `build/blackhole.exe`，在配置面板选"主屏"模式 + "始终显示"，保存配置关闭面板。

观察主屏：
- 黑洞应该能漫游到主屏的左、右、上、下各个区域，不再只困在右上角
- 出生时较小，活动范围约 30%，逐步扩到全屏
- 不会"贴边卡住"（shader 的 `room - wobAmp` 逻辑会自适应）

---

## Task 8: 端到端验证

**Files:** None

- [ ] **Step 1: 验证主屏模式**

1. 配置面板选"显示器模式 = 主屏"，"始终显示"，保存关闭
2. 黑洞应该只在主屏出现，副屏不受影响（无窗口、无捕获）

检查 `blackhole_debug.txt`：
- 应有 `displayMode=0 window=1920x1080 @(0,0)` 之类的日志（具体分辨率看你的主屏）
- 应有 `Primary capture: ...` 日志
- 不应有 `Initializing WGC/DXGI secondary` 日志

- [ ] **Step 2: 验证副屏模式**

1. 配置面板选"显示器模式 = 副屏"，保存关闭
2. 黑洞应该只在副屏出现，主屏不受影响

检查 `blackhole_debug.txt`：
- 应有 `displayMode=1 window=... @(<副屏 x>,<副屏 y>)`
- 主屏捕获器初始化时 hMon 是副屏的 HMONITOR（看日志可能不明显，但 `WGC initialized: <副屏分辨率>` 应该匹配副屏）

- [ ] **Step 3: 验证主+副穿梭模式**

1. 配置面板选"显示器模式 = 主+副穿梭"，保存关闭
2. 黑洞应该能从主屏飞到副屏，再飞回来，覆盖两屏

检查 `blackhole_debug.txt`：
- 应有 `displayMode=2 window=<总宽>x<maxH> @(<winX>,<winY>)`
- 应有 `Initializing WGC/DXGI primary` 和 `Initializing WGC/DXGI secondary` 两条
- 应有 `Primary capture: ... crossScreen=1`
- 两个捕获器都应有 `[OK] ... initialized` 日志

- [ ] **Step 4: 验证向后兼容**

手动创建一个 9 字段的旧配置文件（不含 displayMode）：

```bash
echo "# Blackhole Presets v4" > /d/ghostty-blackhole-main-main/blackhole_presets.txt
echo "0 300 5.250 1 0 0 0 1.000 -1" >> /d/ghostty-blackhole-main-main/blackhole_presets.txt
echo "8" >> /d/ghostty-blackhole-main-main/blackhole_presets.txt
# 后续 8 个预设行（从备份复制或用默认）
```

启动 `build/blackhole.exe`：
- 应正常加载（不崩溃）
- "显示器模式" Combo 应显示"主屏"（displayMode 默认 0）

清理：测试后从配置面板"恢复默认" + "保存配置"恢复完整配置。

- [ ] **Step 5: 验证无副屏的边界情况**

如果你暂时拔掉副屏（或在不接副屏的机器上跑），选"副屏"或"主+副穿梭"模式：
- 副屏模式：fallback 到主屏，日志应有 `No secondary monitor, fallback to primary`
- 主+副穿梭：fallback 到主屏单捕获，日志应有 `No secondary monitor, cross-screen mode fallback to primary`

---

## Self-Review

**Spec coverage:**
- ✅ 配置 displayMode 字段（Task 2）
- ✅ 显示器枚举模块（Task 1）
- ✅ 窗口位置参数化（Task 3）
- ✅ 捕获器接受 HMONITOR（Task 4）
- ✅ GL 纹理子区域上传（Task 5）
- ✅ main.cpp 整合显示器选择 + 双捕获器（Task 6）
- ✅ Shader 移动范围扩展（Task 7）
- ✅ 端到端验证（Task 8）
- ✅ 持久化第 10 字段 + 向后兼容（Task 2 + Task 8 Step 4）
- ✅ 边界情况：无副屏 fallback（Task 2 + Task 8 Step 5）

**Placeholder scan:** 无 TBD/TODO。所有步骤含具体代码或命令。Task 6 Step 5 提到的 `framePri` 作用域问题已给出修正方案（用 `gotPri` bool 标志）。

**Type consistency:**
- `MonitorInfo` 结构在 monitors.h 定义，main.cpp 使用 `monPrimary.hMon` / `monSecondary.rc.left` 等字段一致
- `WGC_Init(WGCCapture&, HMONITOR)` / `DXGI_Init(DXGICapture&, HMONITOR)` 签名在 .h 和 .cpp 一致
- `GLTex_UploadRegion(GLTextureUpload&, const void*, int, int, int, int, int, int)` 签名一致
- `Win32GL_Init(Win32GL&, const char*, int, int, int, int)` 6 参数签名一致
- `displayMode` (int) / `useWGC` (bool) / `crossScreen` (bool) 命名一致

**Note on Task 7 string matching:** GLSL 字符串替换依赖精确匹配，实际执行时若 `body.find(...)` 返回 `npos`，需要用 `grep -n` 在 `blackhole.glsl` 查实际字符串调整匹配模式。这是已知风险，已在 Task 7 步骤里明确标注"用 grep 确认精确字符串"。

无重大问题。
