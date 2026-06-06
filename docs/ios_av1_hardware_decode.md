# iOS / macOS 上启用 AV1 硬件解码（VideoToolbox）

本文档记录如何让 pilipala 在 iOS / macOS（Apple Silicon）上对 **AV1（`av01`）** 视频使用 **硬件解码**，
而不是回退到 dav1d 软件解码。

> 适用硬件：带 AV1 硬件解码单元的 Apple 芯片 —— **A17 Pro（iPhone 15 Pro 起）/ M3 及以后**
> （含 iPad Pro M4 / M5）。更早的设备没有 AV1 硬解单元，只能软解。

---

## 1. 根因

pilipala 通过 `media_kit`（内部是 mpv + FFmpeg）播放视频。iOS/macOS 上的硬解走
mpv → FFmpeg 的 `videotoolbox` hwaccel。

AV1 的 VideoToolbox 硬解依赖 FFmpeg 的 **`av1_videotoolbox`** 解码器，该特性在
**FFmpeg 7.0（2024）** 才合入（参见 FFmpeg trac #10642 / `libavcodec/videotoolbox_av1.c`）。

而 media_kit 的 iOS/macOS 原生库由
[`media-kit/libmpv-darwin-build`](https://github.com/media-kit/libmpv-darwin-build)
构建，其 `packages.lock.nix` 至今仍锁定 **FFmpeg 6.0 + mpv 0.36.0 + dav1d 1.2.1**，
**6.0 没有 `av1_videotoolbox`**。因此无论 App 怎么配置，AV1 都只能软解。

结论：**必须重建一份基于 FFmpeg 7.0+ 的 libmpv，并让 pilipala 的 iOS/macOS 构建指向它。**
这部分是原生二进制工作，需要在 **macOS** 上完成。

构建链：

```
pubspec.yaml
  └─ media_kit_libs_ios_video / media_kit_libs_macos_video   (Flutter 插件)
       └─ ios/Makefile: curl 下载 libmpv-darwin-build 的 release 产物(xcframework) + 校验 SHA256
            └─ libmpv-darwin-build (Nix flake): 编译 mpv + ffmpeg + dav1d → 打包 *.xcframework → 发布 release
```

App 侧（Dart）的 hwdec 配置已在 `lib/plugin/pl_player/controller.dart` 完成
（iOS/macOS 且开启硬解时显式 `hwdec=videotoolbox`），但**只有完成下面的原生重建后才会真正生效**。

---

## 2. 步骤一：重建 libmpv（FFmpeg 7.x）

在 **macOS**（建议 Apple Silicon）上：

```bash
# 1. 安装 Nix（带 flakes）
sh <(curl -L https://nixos.org/nix/install)
mkdir -p ~/.config/nix && echo 'experimental-features = nix-command flakes' >> ~/.config/nix/nix.conf

# 2. fork 并克隆
git clone https://github.com/<你的账号>/libmpv-darwin-build
cd libmpv-darwin-build
```

编辑 **`packages.lock.nix`**，升级以下依赖：

| 依赖 | 原值 | 改为 | 说明 |
|------|------|------|------|
| `ffmpeg` | `6.0` | `7.1`（或 `7.0`） | 引入 `av1_videotoolbox`，**必须** |
| `mpv` | `0.36.0` | `0.38.0`+ | mpv 0.36 无法对 FFmpeg 7 API 编译，**必须**一起升 |
| `dav1d` | `1.2.1` | `1.4.x`（可选） | 软解回退路径，建议顺带升 |

> 每个条目都有 `version` / `url` / `sha256`（或 `hash`）三个字段。改版本号和 URL 后，
> `sha256` 先填占位（如 `lib.fakeHash`），首次 `nix build` 会报出真实哈希，再回填即可；
> 这是 Nix 的标准做法，**哈希由构建过程产出，不要手编**。

FFmpeg 在 darwin 上默认启用 `--enable-videotoolbox`，`av1_videotoolbox` 会随之自动编入，
**通常无需额外 configure flag**；构建后用 `ffmpeg -hwaccels` / `ffmpeg -decoders | grep av1` 确认含
`av1_videotoolbox`。

构建 iOS + macOS 的 video 版本产物：

```bash
# 产物类型参考 `nix flake show` 列出的 target
nix develop -c make VERSION=v0.7.1-av1 \
  TARGET=mk-out-archive-libs-ios-universal-video-default
nix develop -c make VERSION=v0.7.1-av1 \
  TARGET=mk-out-archive-libs-macos-universal-video-default
```

得到对应的 `*.xcframework` 压缩包，记录其 **SHA256**（`shasum -a 256 <file>`）。
把这些产物发布到你 fork 仓库的 Release（tag 如 `v0.7.1-av1`），拿到下载 URL。

---

## 3. 步骤二：让 pilipala 指向自定义 libmpv

`media_kit_libs_ios_video` / `media_kit_libs_macos_video` 的 `ios|macos/Makefile` 里写死了
下载 URL 和 SHA256。两种接法，任选其一：

### 方案 A（推荐）：fork media_kit，改 Makefile，pubspec 覆盖

1. fork `media-kit/media-kit`，编辑：
   - `libs/ios/media_kit_libs_ios_video/ios/Makefile`
   - `libs/macos/media_kit_libs_macos_video/macos/Makefile`

   把其中的 `curl -L https://github.com/media-kit/libmpv-darwin-build/releases/download/v0.7.0/...`
   下载地址改成你步骤一发布的 URL，并把校验用的 **SHA256 改成你产物的哈希**。

2. 在 pilipala 的 `pubspec.yaml` 的 `dependency_overrides` 增加指向你 fork 的覆盖：

   ```yaml
   dependency_overrides:
     # ...现有的 media_kit / media_kit_video 等保留...
     media_kit_libs_ios_video:
       git:
         url: https://github.com/<你的账号>/media-kit
         path: libs/ios/media_kit_libs_ios_video
     media_kit_libs_macos_video:
       git:
         url: https://github.com/<你的账号>/media-kit
         path: libs/macos/media_kit_libs_macos_video
   ```

### 方案 B：本地替换（快速验证用）

直接把构建出的 `*.xcframework` 解压放到
`~/.pub-cache/.../media_kit_libs_ios_video/ios/Frameworks/` 覆盖原文件，
并相应修改该插件 `Makefile` 中的 SHA256 校验（或临时跳过校验）。仅用于本机验证，不可持久化。

完成后：

```bash
flutter clean
cd ios && pod deintegrate && pod install && cd ..
flutter pub get
flutter build ios   # 或在 Xcode 中跑真机
```

---

## 4. 步骤三：App 侧 hwdec 配置（已完成）

`lib/plugin/pl_player/controller.dart` 在创建 `VideoController` 后，对 iOS/macOS 且开启硬解时：

```dart
if (enableHA && (Platform.isIOS || Platform.isMacOS)) {
  await pp.setProperty("hwdec", "videotoolbox");
}
```

这是为了绕过 media_kit 默认 `hwdec=auto-safe` 安全名单可能不含 AV1 的问题，显式让
AV1 走 VideoToolbox。若真机上出现画面异常/黑屏（零拷贝互操作问题），可改为
`videotoolbox-copy`（回拷到内存，略损效率但兼容性更好）。

> 用户需在「设置 → 播放设置 → 开启硬解」中打开硬解（`enableHA`），AV1 选 `av01`。

---

## 5. 验证

在真机上播放一个 **AV1（av01）** 视频，确认是否硬解：

- **mpv 日志**：让 media_kit 输出 mpv 日志，应看到类似
  `Using hardware decoding (videotoolbox).` 且 `Codec: av1 ... (videotoolbox)`。
  软解时则是 `Using software decoding.` / `(dav1d)`。
- **Xcode → Instruments**：硬解时 CPU 占用显著低、GPU/VideoToolbox 活动上升，发热与耗电明显下降。
- 对照：同一视频切到 H.264(`avc1`)/HEVC(`hev1`)本就走硬解，可作为参照基线。

---

## 6. 备注 / 风险

- mpv 0.38+ 与 FFmpeg 7 的组合需在构建后跑通基本播放，注意 API 变更导致的编译/运行问题。
- A17 Pro / M3 以下设备即便完成本改造也**无法**AV1 硬解（无硬件解码单元），会自动软解。
- 这是 fork + 自维护原生库的方案，后续 media_kit 官方若升级到 FFmpeg 7，可切回官方版并移除覆盖。
- 持续关注 `media-kit/libmpv-darwin-build` 是否官方升级 FFmpeg（届时本文档大部分步骤可省）。
