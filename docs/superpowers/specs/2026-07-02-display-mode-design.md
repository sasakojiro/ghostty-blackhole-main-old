# 显示器模式选择 Design Spec

## 目标

让黑洞能在用户选择的显示器范围内活动：主屏、副屏、或主+副穿梭。当前黑洞永远固定在主屏左上角的渲染窗口里，且 shader 的移动逻辑把 `center` 限制在右上半区，视觉上只能看到"第一象限"漫游。

## 范围

两台显示器的用户。三台以上不支持（副屏自动识别只挑第一个非主屏）。

## 三个子问题

1. **窗口放哪？** — Win32 层决定渲染窗口覆盖哪个屏幕区域
2. **抓哪张屏？** — WGC/DXGI 捕获源的选择
3. **shader 漫游范围？** — 让 `center` 覆盖整窗口而非右上半区

## 配置

`BlackholeConfig`（[src/gui_config.h](src/gui_config.h)）新增字段：
```cpp
int displayMode = 0;  // 0=主屏, 1=副屏, 2=主+副穿梭
```

UI 在"捕获方式"Combo 下方新增：
```cpp
const char* displayModes[] = { "主屏", "副屏", "主+副穿梭" };
ImGui::Combo("显示器模式", &cfg.displayMode, displayModes, 3);
```

持久化：配置文件第二行扩展第 10 个字段 `displayMode`。旧 9 字段文件默认 `0`。

## 显示器识别

新增辅助模块 [src/monitors.h](src/monitors.h) / [src/monitors.cpp](src/monitors.cpp)：

```cpp
struct MonitorInfo {
    RECT rc;          // 虚拟桌面坐标
    bool isPrimary;   // MONITORINFOF_PRIMARY
    HMONITOR hMon;
};

// 返回所有显示器，按枚举顺序。主屏在前。
std::vector<MonitorInfo> EnumerateMonitors();

// 主屏 = isPrimary==true；副屏 = 第一个 isPrimary==false
// 若无副屏，返回主屏（fallback）
MonitorInfo GetPrimaryMonitor();
MonitorInfo GetSecondaryMonitor();  // fallback 到主屏
```

实现用 `EnumDisplayMonitors` + `GetMonitorInfoW`。

## 窗口位置与大小

`Win32GL_Init`（[src/win32_gl.cpp](src/win32_gl.cpp)）签名扩展：
```cpp
bool Win32GL_Init(Win32GL& wgl, const char* title, int x, int y, int width, int height);
```
调用方根据 `displayMode` 算出 (x,y,w,h)：
- `displayMode==0`（主屏）：x,y = 主屏 `rc.left/top`，w,h = 主屏宽高
- `displayMode==1`（副屏）：x,y = 副屏 `rc.left/top`，w,h = 副屏宽高
- `displayMode==2`（主+副）：x,y = `(SM_XVIRTUALSCREEN, SM_YVIRTUALSCREEN)`，w,h = `(SM_CXVIRTUALSCREEN, SM_CYVIRTUALSCREEN)`

`Win32GL_Show`（[src/win32_gl.cpp:316](src/win32_gl.cpp#L316)）的 `SetWindowPos` 改用 wgl 里记录的目标位置（不再固定 0,0）。`Win32GL` 结构新增 `int targetX, targetY` 字段，Init 时填入，Show 时使用。

## 捕获器多实例化

### 当前状态

`WGCCapture` / `DXGICapture` 是单例结构体，`WGC_Init` / `DXGI_Init` 内部硬编码 `MONITOR_DEFAULTTOPRIMARY` / `EnumOutputs(0)`。

### 改动

**WGC**（[src/capture_wgc.cpp](src/capture_wgc.cpp)）：
- `WGC_Init` 签名加 `HMONITOR hMon` 参数
- `WGC_ProbeBorderSupport` 内部调用保持用主屏（探测不需要副屏）
- `CreateForMonitor` 调用用传入的 `hMon`

**DXGI**（[src/capture_dxgi.cpp](src/capture_dxgi.cpp)）：
- `DXGI_Init` 签名加 `HMONITOR hMon` 参数
- 遍历 `EnumOutputs`，对每个 output 调 `QueryInterface(IDXGIOutput1)` 后用 `GetDesc(DXGI_OUTPUT_DESC)`，比对 `desc.Monitor == hMon` 找到匹配的 output
- 在匹配的 output 上 `DuplicateOutput`

### 双捕获器管理（仅 displayMode==2）

`main.cpp` 渲染循环里：
- 主屏和副屏各起一个 `WGCCapture` 或 `DXGICapture`（按 `cfg.captureMode` 决定每个用哪种捕获器）
- 副屏若不存在（只有一个显示器）→ fallback 到主屏单捕获
- 两个捕获器都要走各自的预热流程

## GL 纹理与拼接上传

### 单屏模式（displayMode 0 或 1）

行为不变。GL 纹理大小 = 单屏分辨率，单捕获器，单次上传。

### 主+副穿梭模式（displayMode 2）

**GL 纹理**：尺寸 = `(SM_CXVIRTUALSCREEN, SM_CYVIRTUALSCREEN)`，是虚拟桌面整体大小。

**每帧上传**：
1. 从主屏捕获器取帧 → 上传到 GL 纹理的 `(主屏.rc.left - 虚拟桌面.left, 主屏.rc.top - 虚拟桌面.top)` 子区域
2. 从副屏捕获器取帧 → 上传到 GL 纹理的 `(副屏.rc.left - 虚拟桌面.left, 副屏.rc.top - 虚拟桌面.top)` 子区域
3. 两屏分辨率不同的"留空区域"用黑色填充（`glTexSubImage2D` 上传一块全 0 的缓冲）

**实现**：在 `GLTextureUpload` 结构里新增 `UploadRegion(pData, rowPitch, dstX, dstY, regionW, regionH)` 方法，内部调 `glTexSubImage2D`。

## Shader 调整

### `iResolution`

`iResolution` uniform = 虚拟桌面尺寸（跨屏模式）或单屏尺寸（单屏模式）。`main.cpp` 渲染循环每帧上传时按 `wgl.width / wgl.height` 设置，这个 `wgl` 本身就是虚拟桌面大小（Init 时定好的）。

### `center` 移动范围

`buildFragmentShader`（[src/main.cpp](src/main.cpp)）新增运行时替换：把 [blackhole.glsl:386-387](blackhole.glsl#L386-L387) 的
```glsl
vec2  fullLo = vec2(min(xPad, 0.5), marg);
vec2  fullHi = vec2(max(0.5, 1.0 - xPad), max(marg, 1.0 - (WORK_AREA + 0.03 + marg)));
```
替换为
```glsl
vec2  fullLo = vec2(xPad, marg);
vec2  fullHi = vec2(1.0 - xPad, max(marg, 1.0 - (WORK_AREA + 0.03 + marg)));
```
这样 `center` 能覆盖整窗口 `[0,1]` 范围而非右上半区。

### `reach` 初始值

当前 `reach = mix(0.06, max(TOKEN_REACH, 0.06), g)` 从 6% 涨到 40%（`TOKEN_REACH=0.4`），导致黑洞初期被锁在 home corner 附近。改为：
```glsl
float reach = mix(0.30, 1.0, g);
```
从小也开始覆盖 30% 区域，最终覆盖全屏。保留"从小到大"的生长动画感，但起步范围更宽，不会被困在角落。

### `WORK_AREA`

当前 shader 有 `WORK_AREA` 底部保护（黑洞不进入屏幕下方 18%），我们在 `buildFragmentShader` 已经把它设为 `0.0` 并移除 shield。所以"全屏移动"已经覆盖了 Y 轴。无需再改。

## 渲染循环调整

`main.cpp` 渲染循环：
- 单屏模式：保持现状（单捕获器，单次上传）
- 跨屏模式：
  - 每帧从两个捕获器分别取帧
  - 各自 `WGC_CopyToStaging` / `DXGI_CopyToStaging` → `GLTex_UploadRegion` 到对应子区域
  - 各自 `WGC_UnmapStaging` / `DXGI_UnmapStaging` + `ReleaseFrame`（DXGI 必须）

## 退出与清理

跨屏模式下两个捕获器都要走 `WGC_Release` / `DXGI_Release`。

## 边界情况

- **只有一个显示器**：用户选了"副屏"或"主+副"，但系统里没有副屏 → fallback 到主屏单捕获。日志记一条 `[WARN] No secondary monitor, fallback to primary`。
- **两屏分辨率不同**：虚拟桌面是两屏外接矩形，下方/上方可能有"无显示器"的空白区域。这些区域 GL 纹理填黑，shader 采样到黑色 → 黑洞扭曲黑色 = 黑色（视觉上是一个黑色矩形空白，黑洞飞过去时背景是黑的）。这是可接受的妥协。
- **两屏位置关系**：副屏可能在主屏右边、左边、上面、下面。虚拟桌面坐标系自动处理，`SM_XVIRTUALSCREEN` 可能为负。

## 不涉及

- shader 的光线积分、吸积盘、星空逻辑不变
- 固定大小功能、捕获方式选择不受影响
- D3D11 路径不涉及
- 拖动窗口、多显示器热插拔不处理（启动时枚举一次，运行中不监听 `WM_DISPLAYCHANGE`）

## 测试与验证

无单元测试框架。验证手段：
1. 构建成功
2. 运行 `--render` 模式，检查 `blackhole_debug.txt` 里两个捕获器都 init OK、预热帧数正常
3. 视觉验证：
   - 主屏模式：黑洞只在主屏，漫游范围覆盖整个主屏
   - 副屏模式：黑洞只在副屏，漫游范围覆盖整个副屏
   - 主+副模式：黑洞能从主屏飞到副屏、再飞回来
4. 配置持久化：保存+重载，displayMode 字段正确
5. 向后兼容：旧 9 字段配置文件 displayMode 默认 0

## 工作量评估

| 模块 | 改动量 |
|---|---|
| 新增 monitors 模块 | ~60 行 |
| `Win32GL_Init` / `Show` 位置参数化 | ~15 行 |
| `WGC_Init` / `DXGI_Init` 加 HMONITOR 参数 | ~20 行 |
| `GLTex_UploadRegion` | ~10 行 |
| `main.cpp` 双捕获器管理 + 拼接上传 | ~80 行 |
| Shader 替换 | ~5 行 |
| UI + 持久化 | ~15 行 |
| 总计 | ~200 行新代码，4-5 个文件改动 |
