# 烬城突围 · Ember Citadel 测试与构建验证报告

- **验证日期**：2026-12-30 (UTC+8)
- **项目目录**：`/workspace/ember-citadel-3d`
- **工具链**：Node v24.24.0 · npm 11.21.2 · Blender 4.3.2 · Vite 6.4.6 · TypeScript 5.7.3 · Vitest 3.2.7

## 1. Blender 3D 资产生成与校验结果

执行命令：`/usr/bin/blender --background --python scripts/generate_assets.py`

所有 9 个 `.glb` 文件均通过 Vitest 自动化头校验（Magic `glTF`、glTF Version `2`、Header Length 与实际文件字节一致、单文件严格 `< 300 KB`）：

| 模型文件 | 说明 | 大小 (Bytes) | 大小 (KB) | 状态 |
| --- | --- | ---: | ---: | --- |
| `hero.glb` | 余烬守卫英雄（披风/肩甲/发光护目镜/阔剑） | 42,324 | 41.3 KB | PASS |
| `enemy_stalker.glb` | 灰烬潜行者（敏捷近战尖刺单位） | 23,348 | 22.8 KB | PASS |
| `enemy_acolyte.glb` | 余烬祭司（悬浮兜帽远程法杖单位） | 32,996 | 32.2 KB | PASS |
| `enemy_charger.glb` | 黑曜冲锋者（重甲牛角巨盾蛮兵） | 28,688 | 28.0 KB | PASS |
| `boss_warden.glb` | 熔炉守望者 Boss（王冠/熔核/巨型战锤） | 48,480 | 47.3 KB | PASS |
| `pillar.glb` | 雕纹黑曜石柱（余烬符文环） | 15,040 | 14.7 KB | PASS |
| `brazier.glb` | 华丽余烬火盆 | 20,444 | 20.0 KB | PASS |
| `portal.glb` | 符文光环传送门 | 44,020 | 43.0 KB | PASS |
| `urn.glb` | 可破坏余烬陶罐 | 26,932 | 26.3 KB | PASS |
| **合计** | **9 个 GLB 模型** | **282,272** | **275.7 KB** | **全部通过** |

## 2. Vitest 自动化单元与无头仿真测试

执行命令：`npm test`（退出码 0）

- **测试文件**：6 passed (6)
- **测试用例**：23 passed (23)，100% 通过
- **覆盖范围**：
  - `tests/rng-levelgen.test.ts` (4 tests)：种子 PRNG 确定性、5 房间程序化生成与边界合法性、不同种子布局差异、9 个 GLB 二进制头与体积校验。
  - `tests/combat.test.ts` (5 tests)：三段连招倍率（1.0 / 1.25 / 1.65）、暴击倍率、冲刺无敌帧格挡伤害、灼烧 DoT 持续伤害与过期、连锁烬雷弹射目标选取。
  - `tests/enemies-boss.test.ts` (3 tests)：潜行者预警→攻击状态机、祭司直线预警与投射物生成、熔炉守望者 ≤50% HP 进入二阶段狂暴及 360° 弹幕环与击杀胜利。
  - `tests/relics-restart.test.ts` (3 tests)：8+ 遗物属性叠加（含狂烬核心低血量阈值）、清房三选一→开启传送门→过图流程、角色死亡与一键重开全状态重置。
  - `tests/touch-controller.test.ts` (2 tests)：左摇杆 + 右侧攻击/冲刺独立 `pointerId` 并发多点触控无冲突、死区过滤与桌面键鼠回退。
  - `tests/polish.test.ts` (6 tests)：内联 SVG favicon、完全重叠敌人及场地角落的平滑分离与边界约束、敌人与英雄保持距离且仍处于近战范围、0.45 秒受击无敌帧、仅首层第 1 房降低敌方伤害及重开重置、FPS 在 2–144 帧率下的真实读数。

## 3. 生产构建与产物体积

执行命令：`npm run build` (`tsc --noEmit && vite build`，退出码 0)

- **TypeScript 严格模式检查**：0 errors, 0 warnings
- **Vite 生产构建**（`base: './'`）：0 errors, 0 warnings
  - `dist/index.html`：7.45 kB (gzip: 2.49 kB)
  - `dist/assets/index-CPWHLgQF.css`：9.59 kB (gzip: 2.80 kB)
  - `dist/assets/index-BDB8wtPN.js`：107.64 kB (gzip: 33.71 kB)
  - `dist/assets/three-CAsdtLsf.js`：525.52 kB (gzip: 132.60 kB)
  - `dist/assets/models/*.glb`：9 个模型，共 275.7 KB

## 4. 浏览器验证与发布前优化

### 优化前的可视浏览器测试

可视浏览器测试确认：3D 竞技场、英雄、敌人、攻击预警、战斗、烬爆（Ember Nova）、角色死亡与重新开始均正常工作。该轮测试发现 favicon.ico 404、移动端画面偏暗、敌人拥挤遮挡、初始战斗承伤过高，以及 SwiftShader 下 FPS 显示 20 等问题。

### 本次优化内容

1. **Favicon**：在 `index.html` 中添加内联 SVG data-URI 火焰图标，不再依赖 `/favicon.ico`。
2. **光照**：半球光强度由 0.72 提升至 1.0，新增 0.18 强度的环境光；蓝色轮廓光由 0.65 提升至 0.95；英雄暖光由 2.2 提升至 2.8，并新增跟随英雄的冷色背光，提升移动端轮廓与竞技场可读性。
3. **敌人分离**：将原先的敌人分离改为与时间步长相关的平滑排斥，增大间距，处理多个敌人完全重叠的情况，Boss 受排斥影响更小；敌人与英雄之间也会平滑分离，允许英雄冲刺穿过敌人；分离后重新约束到竞技场边界与石柱之外。
4. **初始战斗节奏**：受击无敌帧由 0.35 秒延长至 0.45 秒，阻止期间的重复伤害。首层第 1 房敌人基础伤害降低 20%：潜行者 14 → 11.2（实际结算 11），祭司 15 → 12；其他房间及无尽模式保持原有伤害。
5. **FPS 读数**：原实现使用限制在 0.001–0.05 秒的游戏更新 `dt` 计算 FPS，因此慢于 20 FPS 时仍会显示约 20 FPS。现将 FPS 统计与游戏更新分离，使用相邻动画帧的真实时间间隔计算总帧数/总耗时；游戏物理仍保留原来的单步时间上限。

### 优化后的无头浏览器复查

使用 Chrome 无头模式（SwiftShader，1024×600）加载生产构建并开始游戏：

- 内联 SVG 图标可正常解码；13 次页面与资源请求全部返回 200，未请求 `/favicon.ico`，无 404。
- 由于通过脚本合成点击启动游戏（非真实用户手势），浏览器出现一次 AudioContext 自动播放警告；除此以外未记录控制台错误或警告。
- HUD 显示实际较低帧率：4、7、8、8、8 FPS，证明读数不再被抬高限制为 20 FPS。此项修正仅修复计数，不改变软件渲染本身的性能。
- 截图确认战斗场景正常渲染，首次受击后英雄生命值为 109 / 120，符合第 1 房调整后的伤害。

## 5. 独立交付包

- 路径：`/workspace/ember-citadel-3d/deliverable/ember-citadel-3d-package.tar.gz`
- 包含内容：`dist/`、`README.md`、`TEST_REPORT.md`
