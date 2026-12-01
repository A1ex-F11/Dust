# Dust2 — UE 5.8 单人科幻战术 FPS Demo（C++ / Blueprint）

基于 Unreal Engine 5.8 的单人 FPS 完整玩法闭环：补给 → 多区域交火清场开门 → 检查点存档 → 回防拆除 C4。
C++ 持有核心运行时状态与规则，蓝图负责关卡编排、表现与参数配置。

| 快速入口 | 链接 |
|---|---|
| Windows Shipping 试玩包（百度网盘，提取码 `ouvh`） | https://pan.baidu.com/s/1ncpKmJj749WZti2iJj5jOg?pwd=ouvh |
| 技术讲解视频（Bilibili） | https://b23.tv/oXTChwN |
| 完整实机流程视频（Bilibili） | https://b23.tv/VfyjH8I |
| 完整技术文档 | https://docs.qq.com/pdf/DTmRUUGF3RnNTekJV |
| 武器系统独立插件 | https://github.com/A1ex-F11/UEWeaponKit |

## 量化成果

- **5 把武器**接入同一套 C++ 武器运行时（半自动 / 全自动 / 三连发 / 逐发装填），配置由 Data Asset 驱动
- **8 名敌人同场**交战场景完成性能采样与定位优化（Unreal Insights / stat unit）
- **自动化测试**：伤害规则、武器与瞄准等多组用例通过；抽离的 UEWeaponKit 插件在全新宿主工程独立编译通过，测试 **28/28**
- **Windows Shipping 独立包**已交付并完成全流程实机回归（C4 超时失败重试 → 恢复装备与血量 → 拆弹成功）
- 配置迁移清理 **15 处旧引用，复跑 0 残留**

## 5 分钟导读（建议阅读顺序）

1. 武器运行时与双槽库存 → `Source/` 中 `WeaponRuntime.cpp`、`WeaponInventoryComponent.cpp`
2. 换弹时序（ReloadReady 动画通知提交） → `WeaponPresentationComponent.cpp`
3. 纯数据检查点 → `DustMissionRoute.cpp`、`DustGameSessionSubsystem.h`
4. 敌人 AI（Perception + StateTree） → `DustEnemyStateTreeTasks.cpp`、`DustEnemyWeaponComponent.cpp`
5. 性能排查记录 → 技术文档“用采样定位动画、AI 与拾取的更新开销”一节

## 架构与核心模块

项目采用 **C++ / Blueprint 混合架构**：C++ 持有权威运行时状态、稳定规则与受控 API；蓝图负责输入接线、关卡编排、HUD 表现、动画蓝图与参数调优。同一动作的业务状态只由对应模块提交，界面与动画消费事件更新表现。

### 1. 武器运行时与可复用插件（`AWeaponRuntime` / `UEWeaponKit`）

- `TryCommitFireWithResult` 统一射速、弹药与换弹门禁，成功提交后才生成射击方向并结算，避免表现层二次结算
- 换弹状态机通过蒙太奇 `ReloadReady` 通知提交弹药并放行开火；切枪、死亡时按请求编号取消，防止迟到回调误补弹
- 核心武器能力已抽离为独立插件 `UEWeaponKit`，采用独立反射前缀，可与主工程同工程共存

### 2. 纯数据检查点系统（`FCheckpointData`）

- 快照只序列化纯数据（生命值、双槽武器类/弹药/射击模式、任务阶段、拾取消费 ID、已阵亡敌人稳定 ID），不保存 Actor 引用
- 开门动作成功后才提交快照，失败保留上一个有效检查点；关卡重载后按纯数据重建，规避跨关卡悬空引用

### 3. 敌人 AI 战斗系统（AI Perception + StateTree）

- 视觉/听觉感知分级：脚步、普通枪声、消音枪声按不同范围上报，先调查声源、确认后才交火
- StateTree 编排接近、站稳交火、拉开距离、换弹、最后目击点搜索；武器组件独立校验射程、视线与枪口遮挡
- 三档难度由 Data Asset 统一驱动预放与延迟生成的敌人

### 4. 任务状态机与终局门禁

- 五区域遭遇以“到达 / 清场”条件推进任务路线，HUD 由状态变化委托驱动
- 终局由 GameMode 统一裁决，成功、超时与玩家死亡互斥提交，防止重复结算

## 性能排查与典型问题

- 用 Unreal Insights、stat unit 与 Tick/Timer 对比 8 敌人存活、尸体留场、尸体清理三阶段，定位到隐藏骨骼无效更新、拾取物空闲骨骼更新、同次 AI 决策重复视线查询三处开销，并按状态启停逐项落地
- 使用 Crash Reporter 调用栈定位并修复 `TryCommitFire` 误递归导致的栈溢出崩溃
- 修复删减动画采样后旧缓存导致的打包启动闪退（通过引擎原生 `ResampleData()` 重建保存）

> 说明：不同画面设置与运行模式下帧率不可直接对比，本仓库不给出单一 FPS 数字；定位方法与对照截图见技术文档证据索引。

## 技术边界

- 单机单人，无联机；未使用 GAS，战斗框架为自研组件 + StateTree
- 本仓库为 **C++ 源码与脱敏配置快照**：因第三方动画、环境素材的授权限制，不包含 `Content/` 与打包产物，故不能克隆后直接编译为完整游戏；可运行版本请使用上方 Windows Shipping 试玩包
- 引擎版本 UE 5.8；模块名 `Dust2`，仓库名 `Dust`

## 开发周期与协作说明

- 开发周期：2026 年 7 月 — 11 月（本仓库于 2026 年 9 月建仓，用于源码归档与版本管理）
- 本人主导：玩法设计与系统取舍、C++/蓝图架构边界、关卡搭建与蓝图接线、资产配置、编译与打包、性能剖析与全部实机回归
- 项目复用第三方动画与环境素材（环境为 Fab 的 Modular SciFi Season 1 Starter Bundle）；部分 C++ 实现使用 AI（Codex）辅助协作，核心架构与验证由本人负责

## 仓库目录结构

- `Source/`：游戏模块、数据结构、组件及自动化测试源码
- `Config/`：脱敏后的工程默认配置
- `Docs/`：技术文档与验证记录
- `Dust2.uproject`：工程描述文件（引擎关联 5.8）
