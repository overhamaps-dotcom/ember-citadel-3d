# 烬城突围 · Ember Citadel

原创移动横屏全屏 3D 动作肉鸽（Action Roguelike）垂直切片，基于 **Blender 4.3.2 程序化低模 PBR 管线** + **Vite + TypeScript + Three.js + Web Audio API** 构建，零外部付费服务与版权素材。

## 核心特性

- **Blender 程序化 3D 资产管线**：`scripts/generate_assets.py` 一键生成 9 个风格化黑曜石/余烬 PBR `.glb` 模型（英雄、3 类敌人、多阶段 Boss、雕纹石柱、火盆、传送门、可破坏陶罐），单文件均在 15 KB–48 KB 之间，轻量适配移动端 WebGL。
- **移动横屏全屏与双拇指多点触控**：
  - 适配 `100dvw × 100dvh` 与 `env(safe-area-inset-*)`，内置非阻塞竖屏提示（“建议横屏游玩” + “继续体验”）。
  - 独立 `PointerEvent.pointerId` 追踪：左半屏浮现虚拟摇杆（带死区与半径钳制），右侧人体工学大按钮（攻击三段连招/长按连击/自动索敌、冲刺无敌帧+冷却环、烬爆范围冲击波+冷却环），同时完整支持键鼠回退（`WASD/方向键`、`J/左键`、`Space/Shift`、`K/E`）。
- **完整肉鸽循环**：
  - 确定性种子 PRNG 与 5 房间程序化楼层生成（外庭战斗 → 熔流陷阱 → 秘火藏室 → 黑曜禁卫精英 → 熔炉王座 Boss）。
  - 三段连招、40ms 顿帧（Hitstop）、击退、受击闪烁、暴击、灼烧 DoT、3D 投影飘字、熔岩陷阱、可破坏余烬陶罐（掉落回血球）。
  - 3 种特色敌人 + 多阶段 Boss（熔炉守望者 ≤50% 血量进入狂暴二阶段，释放 360° 弹幕环与重锤震地），清晰地面红圈/直线预警。
  - 8 件真实生效且可叠加的余烬遗物，清理前 4 房触发横屏三选一界面，开启北方传送门进入下一区域；通关支持“再来一局（新种子）”与“无尽挑战”。
- **视觉与音频**：ACESFilmic 色调映射、DPR 上限 1.75、1024×1024 软阴影、程序化石砖/熔岩贴图、漂浮灰烬粒子、纯 Web Audio API 程序化音效引擎（支持静音）及右上角实时 FPS / Draw Call 监控徽章。

## 本地运行与构建

```bash
# 安装依赖
npm install

# 重新生成 Blender 3D GLB 模型（需安装 Blender 4.x）
npm run generate:assets

# 启动开发服务器
npm run dev

# 运行 Vitest 自动化测试
npm test

# TypeScript 类型检查 + 生产构建（输出到 dist/，base: './' 支持本地与 GitHub Pages 子路径）
npm run build
```
