# 手部模型资产说明

> **状态（2026-08-04）：运行时模型已切换为 Godot XR Tools 手（CC0），换模调参进行中。
> 接手状态见 `docs/CURRENT_STATUS.md` 末「交接备忘」。**

当前运行时资产（`guitarHandScene.js` 默认加载）：

- `Hand_Nails_L.gltf` / `Hand_Nails_R.gltf`：26 关节骨骼绑定的成人手模型（含指甲），
  来源于 Godot XR Tools（作者 DigitalN8m4r3 aka Miodrag Sejic，网格源自 MakeHuman CE）。
  许可证：**CC0 1.0 Universal**（公有领域），见
  https://github.com/GodotVR/godot-xr-tools/blob/master/addons/godot-xr-tools/hands/License.md
  左手（L）驱动按弦手、右手（R）驱动拨弦手，由
  `src/core/video/standardFingeringHand.js` 的 rig `godot` 配置档加载
  （骨骼重命名映射 + 合成 thumb_trapez + 模型 +90°X 摆正 + 统一缩放到 0.184m 手长）。
- `caucasian_realistic_baseColor.png`：同一项目的皮肤贴图，同样为 CC0。
  驱动会把材质整体覆盖为淡蓝风格，纹理只影响极端自定义场景。

历史资产（保留作开发期回退对照，**不得对外发布**）：

- `standard_fingering_hand.glb`：21 关节蒙皮手，GLB 内嵌版权字段
  `3D Rigged Hand model © 2026 Emma L. D. Lieker`，下载包未附许可证文件；
  且实测手长仅 99.6mm（约成人一半），是这次换模的原因。
  由 rig `emg` 配置档加载（`DEFAULT_STANDARD_HAND_URL`），**对外发布前必须移除或替换**。

标准手不读取 HaMeR/MANO 视频网格；视频手也不读取标准手的 `leftFinger`。
