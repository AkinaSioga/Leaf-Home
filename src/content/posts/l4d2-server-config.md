---
title: L4D2 正式服配置
description: 16 人合作 · 100 Tick · 多特
publishedAt: 2026-11-24
updatedAt: 2026-12-01
category: 技术
tags:
  - L4D2
draft: false
---

核对日期为 2026-12-01（JST）。文中的「运行值」来自雨云正式服控制台或当前进程，「文件值」是已保存的设置。两者有差异的项目单独列出。

## 进服与云主机

```text
connect l4d2.lostdenia.com:18364
```

| 项目 | 配置 |
|---|---|
| 云主机 | 雨云宿迁游戏云，AMD Ryzen 9 9950X，2 vCPU、4 GB 内存，Ubuntu 24.04.1 LTS |
| 磁盘 | 40 GB 系统盘，20 GB 数据盘挂载到 `/data` |
| 公开列表与 VAC | `-nomaster` 隐藏公开服务器列表，`-insecure` 关闭 VAC |
| 服务 | `l4d2.service`，以 `l4d2` 用户运行，开机自启，`Restart=always` |
| 第三方地图 | 游戏加载 `left4dead2/addons/`。部分大包保存在 `/data/l4d2-maps` 并由 addons 下的链接加载。管理员可用 `!reload_vpk` 刷新 |

## 引擎与队伍

| 项目 | 运行设置 |
|---|---|
| Tick 与网络更新 | 启动参数 `-tickrate 100`，`sv_maxupdaterate=100`，`sv_maxcmdrate=100` |
| 连接与队伍 | `sv_maxplayers=16`，`+sv_setmax 31` 为生还者、Bot 和特感保留引擎槽位 |
| 文件一致性和大厅 | `sv_consistency=0`，`sv_lan=0`，`sv_allow_lobby_connect_only=0`，启动参数含 `-nohltv` |
| 服务器首图 | 启动参数 `+map c1m1_hotel` |

`bots.smx` 1.11.8-denia.1 管理生还者加入、队伍补位、接管和发装。`bots_limit=4` 和 `survivor_limit=4` 是四人补位基准，真人少于队伍目标时由 Bot 补位。`bots_join_flags=3` 支持自动加入和 `!join`。`bots_join_limit` 文件写 `16`，运行时为 `-1`，表示插件自身的加入人数上限关闭。连接上限仍由 `sv_maxplayers=16` 控制。管理员可用 `!bot 1` 把补位目标调到一名生还者，`!bot 4` 恢复四人补位。

## 多特刷新

`specialspawner.smx` 已加载，设置位于 `cfg/sourcemod/specialspawner.cfg`。

| 参数 | 运行值 | 文件值 | 含义 |
|---|---|---|---|
| `ss_first_time` | `0.0` | `5.0` | 离开起始安全区后，首轮刷新延迟（秒） |
| `ss_time_min` / `ss_time_max` | `10.0` / `15.0` | `25.0` / `30.0` | 后续刷新的计时范围（秒） |
| `ss_time_mode` | `1` | `1` | 场上特感越少，计时越接近下限 |
| `ss_base_size` / `ss_base_limit` | `4` / `4` | `4` / `4` | 4 名及以下生还者时的每轮目标数与同屏上限 |
| `ss_extra_size` / `ss_extra_limit` | `1` / `1` | `1` / `1` | 超过 4 人后，每多一名生还者，两项各加 1 |
| `ss_spawn_size` / `ss_si_limit` | `4` / `15` | `4` / `15` | 核对时的值。队伍变化时由插件重新计算 |
| `ss_tankstatus_action` | `1` | `1` | Tank 在场时使用另一组特感类型限制及权重 |

## 发装、回血和伤害

| 项目 | 运行值 | 文件值或已保存方案 |
|---|---|---|
| 开局发装 | `bots_give_type=2`，主枪按存活队友的装备质量选择。急救药槽 `bots_give_slot4=3` | `bots_give_type=1`。首开随机一级枪、近战、医疗包，同章真实团灭后重开改为随机二级枪。换章清零团灭状态，正常过关的装备走游戏跨图恢复。急救药槽 `0` |
| 安全门倒数 | `l4d_doorlock_secmin=15`、`l4d_doorlock_secmax=45`（秒） | 两项均为 20 秒 |
| M60 备弹与补弹 | `m60_ammo_reserve=300`，`m60_resupply=1` | `1050` 发备弹，`m60_resupply=0` |
| 步枪、喷子等备弹 | *3 | 对应为 1080、270、90、216、450、1950、540 |
| 药针增益 | `l4d_powerups_plugin_on=1`，使用触发 `l4d_powerups_use_on=1` | 插件总开关 `0` |
| 路程播报 | `l4d_coop_markers_allow=1` | 文件值 `0` |
| 鸟狙与大狙 | `sm_weaponstats` 回读 Scout 伤害 250、AWP 伤害 300 | `cfg/sourcemod/sourcemod.cfg` 里的两条 `sm_weapon` 配置一致 |
| 榴弹发射器弹匣 | 5 发，打完再换弹 | `sm_weapon grenade_launcher clipsize 5` |

回血配置位于 `cfg/sourcemod/l4d2_health_rewards.cfg`。表中回血数值是插件事件参数。女巫秒杀的额外奖励可能与普通击杀事件叠加。M60 的参数来自 `l4d2_improved_prevent_m60_drop.smx`，其他备弹来自 `l4d2_ammo_set.smx`。

### Tank 和 Witch

| 项目 | 运行值 | 文件值 |
|---|---|---|
| Tank 近战伤害 | `l4d2_melee_tank_damage=200.0`，固定每刀 200 HP | `-1.0`，交由游戏按 Tank 最大生命值的 5% 结算 |
| Witch 近战伤害 | `l4d2_melee_witch_damage=-1.0`，交由游戏结算 | `-1.0` |
| Tank 动态血量 | `l4d2_tank_Switch=1`。基础血量 4000，超过 4 名生还者后每多 1 名增加 2500，另有难度倍率 | `cfg/sourcemod/l4d2_tank_announce.cfg` |
| Witch 动态血量 | `l4d2_witch_Switch=1`，`z_witch_health=1000` 是引擎基础值 | 动态血量开关 `0` |

Tank 的血量缩放由 Tank Announcer 管理，AntiMelee 单独覆盖每刀伤害。核对时这两个运行规则同时生效。

## 投票、积分与玩家功能

| 功能 | 使用方式与配置 |
|---|---|
| 一般投票与换图 | `!vt` 打开通用菜单。所有玩家可用 `!vmap` 或 `!maps` 发起换战役投票，用 `!mapnext` 预选下一战役 |
| RTV | `rtv` 或 `!rtv`。参战真人投票达到 `ceil(人数 × 60%)` 后，由达到门槛的投票者选择战役和章节。锁图后参战真人再输一次 `rtv`，约 2 秒后切图。管理员可用 `sm_rtv_reset` 取消 |
| 终章切图 | `mapchanger_finale_change_type` 运行值为 `12`，文件为 `8`。`notify_map_next` 运行值为 `1`。自动弹选图菜单使用的 `4` 位当前未启用 |
| 复活币 | `!fh` 每名玩家每张地图 3 次，成功复活才扣一次。同图团灭和重连保留次数，切到另一章重置。复活为 50 实血，场上至少要有一名存活队友 |
| 积分 | `!points` 查余额，`l4d2_points_notify=1`。Points System 负责积分和存档，Points Only 拦截商店购买命令 |
| 聊天称号 | 管理员可用 `!givetag` 颁发红色「稿子认证」。同章友伤超过 300 HP 自动授予「持枪特感」，本人燃烧瓶对队友累计造成 100 HP 伤害授予「烧比」 |
| 标点与识人 | `!mark` 或角色语音「看」用于手动标点。准星指向真人队友时，游戏教学提示通道只给瞄准者显示昵称。显示依赖客户端开启教学提示。另有 `!names`，由调用者临时显示名字 15 秒 |
| 个人 HUD | `!hud` 分别开关自己的服务器 HUD。`!hudall` 是 root 管理员的全服开关 |
| 命中与喷漆 | `!snd` 控制鱼猫猫命中反馈。自定义音效和图标依赖玩家本机 VPK。喷漆提示由 `l4d2_player_decal.smx` 提供 |
| 角色、闲置与自杀 | `!csm` 选角色，`!afk` 闲置，`!kill` 自杀。返回角色延迟 `0` 秒 |

## 当前加载的 SourceMod 插件（149 项）

运行时 `sm plugins list` 为 149 项，与 `addons/sourcemod/plugins/` 顶层的 149 份 SMX 对应。部分插件提供依赖，部分功能由开关、游戏模式或管理员权限控制。

### 多人、接管与队伍

| 插件 | 作用 |
|---|---|
| `bots.smx` | 管理 16 人合作中的入队、接管、Bot 补位及出生发装。支持 `!join`、`!afk`、`!teams`、`!tkbot` 和管理员 `!bot`。 |
| `survivor_chat_select.smx` | 选择生还者角色，支持 `!csm` 和一代、二代角色共存。 |
| `l4d_survivor_identity_fix.smx` | 修复五名以上生还者的角色身份对应问题。 |
| `l4d2_away_player.smx` | 管理进入闲置和返回角色的延迟。返回角色配置为 0 秒。 |
| `survivor_afk_fix.smx` | 修复闲置后 Bot 接管、重新控制生还者的问题。 |
| `l4d2_kick_afk_player.smx` | 处理长时间闲置挂机。 |
| `l4d2_kick_survivor.smx` | 让管理员用 `!kb` 踢出电脑生还者。 |
| `l4d2_observer_mode.smx` | 闲置时支持双击右键换自由视角。 |
| `l4d2_SpecPrevFreePerspective.smx` | 给闲置状态补自由视角切换。 |
| `l4d2_spec_stays_spec.smx` | 对抗模式旁观者跨图保留旁观状态。 |
| `l4d2_player_team.smx` | 提示玩家切换队伍。 |
| `reservedslots.smx` | SourceMod 保留槽位控制，效果取决于保留槽位配置。 |

### 投票、地图与战役流程

| 插件 | 作用 |
|---|---|
| `l4d2_menu_vote.smx` | `!vt` 通用投票菜单，提供难度、重开章节和踢人等项目。 |
| `l4d2_map_vote.smx` | `!vmap` / `!maps` 发起换战役投票，`!mapnext` 预选下一战役。 |
| `map_changer.smx` | 按救援和统计阶段设置处理战役结束后的切图。 |
| `l4d2_nativevote.smx` | 给其他插件提供原生投票界面接口。 |
| `l4d2_callvote.smx` | 限制游戏自带的投票入口。 |
| `l4d2_change_mode.smx` | 管理员菜单切换游戏模式。 |
| `l4d2_z_difficulty.smx` | 管理员菜单更改游戏全局难度。 |
| `l4d2_custom_difficulty.smx` | 让玩家通过菜单选择个人难度。 |
| `l4d2_simulation.smx` | 按玩家模拟不同难度，也提供管理入口。 |
| `l4d2_pause_game.smx` | 管理员暂停或恢复游戏。 |
| `L4d2_restart_the_chapter.smx` | 管理员手动重开当前章节。 |
| `L4D2_coop_round_restart_delay.smx` | 控制合作团灭后的回合重开等待时间。 |
| `l4d_skip_intro.smx` | 跳过受支持官方战役的开场演出。 |
| `l4d2_finale_stage_fix.smx` | 处理终章卡阶段，并提供救援阶段控制。 |
| `L4D_Elevator_Teleport.smx` | 处理电梯、机关一类流程里落在外面的生还者。 |
| `l4d_doorlock.smx` | 控制安全门及开门倒数。实时值 15–45 秒，配置文件保存 20 秒。 |
| `l4d2_saferoomdoor.smx` | 开关安全门时显示提示，也可限制操作次数。 |
| `safearea_teleport.smx` | 处理长时间未进入终点安全屋的玩家，按配置传送或处死。 |
| `l4d2_survivor_transition.smx` | 按换章前的存活、倒地、挂边和死亡状态整理血量或复活。当前已启用。 |
| `denia_map_status.smx` | 记录地图和过关时的人数，供地图播报读取。 |
| `l4d2_rtv.smx` | RTV 2.0.0，达到 60% 门槛后开放战役和章节选择，再由参战玩家确认切图。 |

### 特感、坦克和女巫

| 插件 | 作用 |
|---|---|
| `specialspawner.smx` | 按生还者人数和在场特感调整刷新。实时计时区间 10–15 秒，文件保存 25–30 秒。 |
| `l4d2_director_commonlimit_block.smx` | 防止导演脚本把普通感染者上限抬到 z_common_limit 以上。 |
| `l4d2_tickrate_enabler.smx` | 设置服务器网络更新和 NextBot 相关参数。正式服 100 Tick，NextBot 实时 10 毫秒。 |
| `l4d2_tank_announce.smx` | Tank 出场提示及按人数和难度缩放 Tank、Witch 的血量。 |
| `l4d2_antimelee.smx` | 分别覆盖近战对 Tank 和 Witch 的伤害。实时为 Tank 固定 200、Witch 交由游戏结算。 |
| `l4d2_tank_random_name.smx` | 为坦克选用自定义名字。 |
| `l4d2_tank_ranking.smx` | 展示玩家对单个坦克的伤害排行。 |
| `l4d2_witch_ranking.smx` | 展示对单个女巫的伤害排行。 |
| `l4d2_GetWitchNumber.smx` | 给女巫编号，供显示、选择和其他插件使用。 |
| `end_safedoor_witch.smx` | 根据配置，在终点安全门附近刷女巫。 |
| `l4d2_remove_witch.smx` | 管理员菜单移除指定女巫。 |
| `l4d2_remove_zombie.smx` | 管理员开启旅游模式或清理感染者。 |
| `l4d2_infected_hp.smx` | 显示特感、坦克或女巫的血量，提供坦克死亡提示。 |
| `l4d2_create_panic.smx` | 提示哪位生还者触发了警报车。 |

### 发枪、装备与药品

| 插件 | 作用 |
|---|---|
| `rygive.smx` | 管理员娱乐与发物品菜单，可手动给武器、处理复活等。Denia 的 F2 绑定对应 `sm_rygive`。 |
| `l4d_gun_cabinet.smx` | 在地图放置可取枪的武器柜。 |
| `l4d2drop.smx` | 提供丢弃武器或道具的功能。 |
| `l4d2_melee_spawn_control.smx` | 修改地图可刷出的近战武器种类。 |
| `l4d2_weapon_attributes.smx` | 提供武器伤害、弹夹等属性的配置接口。 |
| `l4d2_ammo_set.smx` | 调整分武器类别的后备弹药。文件和实时值见上表。 |
| `l4d2_ammo_bit_widener.smx` | 修正较大弹药数值在网络传输和显示时的位宽问题。 |
| `l4d2_item_pickup.smx` | 修复拾取新枪时弹匣没填满的情况。 |
| `l4d2_death_drop_tracker.smx` | 生还者死亡时补掉落副武器，并高亮追踪掉落物。 |
| `incap_magnum.smx` | 为倒地状态提供马格南手枪行为。 |
| `l4d2_health_rewards.smx` | 处理特感、Tank、Witch 击杀奖励，以及救起和打包回血。参数见上表。 |
| `l4d2_daily_revive.smx` | Denia Map Revive 1.1.0，`!fh` 每张地图 3 次，`sm_givefh` 供管理员补偿当前章节次数。 |
| `l4d2_improved_prevent_m60_drop.smx` | 控制 M60 打空后的处理、备弹和补弹。 |
| `l4d2_powerups_rush.smx` | 肾上腺素等道具的动作速度增益，正式服运行总开关为 1。 |
| `l4d2_max_health.smx` | 让服务器可配置生还者最大生命值。 |
| `l4d2_more_medical.smx` | 按生还者人数增加医疗物品。 |
| `l4d2_survivor_invincible.smx` | 管理员菜单调整生还者免伤。 |
| `l4d2_survivors_control.smx` | 管理员菜单调整生还者被特感控制的免疫规则。 |

### HUD、声音、提示与外观

| 插件 | 作用 |
|---|---|
| `hitsound_branches.smx` | 鱼猫猫命中反馈功能的服务端部分，!snd 控制音效和图标选项。 |
| `l4d2_cs_kill_hud.smx` | 显示类似 CS 的击杀 HUD。 |
| `l4d2_damage_show.smx` | 显示或统计攻击伤害，供玩家观察攻击结果。 |
| `l4d2_emshud_info.smx` | 服务器脚本 HUD、滚动字样和时钟。玩家使用 `!hud` 切换自己的 HUD。 |
| `l4d2_bullet_impact.smx` | 给玩家的子弹落点特效设置颜色。 |
| `l4d2_PZDmgMsg.smx` | 屏蔽部分游戏自带的提示。 |
| `l4d_coop_markers.smx` | 播报合作路程百分比。实时开关为 1，文件保存为 0。 |
| `l4d2_player_status.smx` | 提示生还者死亡、被制服等状态。 |
| `l4d2_player_decal.smx` | 提示谁使用了喷漆。 |
| `l4d2_item_hint.smx` | 2.7.8，手动标点及准星私有自动识人。自动识人使用游戏教学提示。 |
| `l4d2_realism_namecheck.smx` | 1.1.0，`!names` 为调用者显示名字 15 秒。 |
| `l4d_explosion_announcer.smx` | 提示谁引燃或打爆了汽油桶等物品。 |
| `l4d_throwable_announcer.smx` | 提示谁投掷了燃烧瓶、土制炸弹等道具。 |
| `SpeakingList.smx` | 显示当前正在使用语音的玩家。 |
| `l4d_MusicMapStart.smx` | 地图开场音乐相关功能。 |
| `l4d_nightvision.smx` | 夜视仪功能。 |
| `thirdstrike_glow.smx` | 濒死发光。此前配置为只标记再倒地就死亡的状态。 |
| `punch_angle.smx` | 减少或消除生还者受伤时的屏幕晃动。 |
| `l4d2_sound_manipulation.smx` | 处理倒地次数配置引起的异常心跳音。 |
| `l4d_christmas_tree.smx` | 生成圣诞树场景道具。 |
| `lerpmonitor.smx` | 显示或监控玩家的插值时间，!lerps 可查看。 |
| `sounds.smx` | SourceMod 的基础声音命令。 |

### 管理、命令与聊天

| 插件 | 作用 |
|---|---|
| `admin-flatfile.smx` | 读取管理员、权限组和权限覆盖配置。 |
| `adminhelp.smx` | 查询可用的 SourceMod 管理命令。 |
| `adminmenu.smx` | 提供 `!admin` 管理菜单及各插件菜单入口。 |
| `antiflood.smx` | 限制频繁发送聊天内容。 |
| `basebans.smx` | 基础封禁、解封命令。 |
| `basechat.smx` | 提供管理员聊天、公告和私聊等命令。 |
| `basecomm.smx` | 静音、禁文字和相关通信管理。 |
| `basecommands.smx` | 通用服务器管理命令。 |
| `basetriggers.smx` | 处理聊天触发的基础服务器信息命令。 |
| `basevotes.smx` | SourceMod 的基础管理员投票命令。 |
| `clientprefs.smx` | 存储玩家个人插件偏好。 |
| `funcommands.smx` | 提供击飞、冻结等管理员娱乐命令。 |
| `funvotes.smx` | 提供部分娱乐类投票命令。 |
| `playercommands.smx` | 提供常用玩家管理命令，如拍打或处死。 |
| `l4d2_admins_simple.smx` | 通过管理员菜单或 `!root` 管理管理员账户。 |
| `l4d2_block_cmds.smx` | 限制指定命令，按配置拦截或处理违规调用。 |
| `l4d2_change_name.smx` | 游戏名称管理和名称修改控制。 |
| `l4d2_change_prevent.smx` | 拦截不允许的改名行为。 |
| `l4d2_say_command.smx` | 提示玩家输入了无效指令。 |
| `l4d2_player_suicide.smx` | 提供玩家自杀命令。 |
| `denia_rcon.smx` | 通过受限网关处理正式服的 QQ 群控请求。 |
| `l4d2_points_system.smx` | Points System 1.9.2h，记录并持久化游戏积分。 |
| `l4d2_points_only.smx` | 1.0.0，关闭积分购买入口。 |
| `hextags_lite.smx` | 1.0.4，保存并显示玩家聊天称号。 |
| `hextags_lite_awards.smx` | 1.2.0，管理员颁发称号及同章友伤、燃烧瓶伤害称号。 |
| `l4d2_abbw_msgrs.smx` | 另一套自杀功能，生还者与感染者均可使用。 |

### 修复与依赖

| 插件 | 作用 |
|---|---|
| `Charger_Collision_patch.smx` | 修复重复角色之间的牛撞碰撞问题。 |
| `Defib_Fix.smx` | 修复电击器在额外生还者等场景下的复活判定。 |
| `LMCCore.smx` | 供外观、模型和部分发光插件使用的共享库。 |
| `WeaponHandling.smx` | 提供换弹、射击间隔、拔枪、挥刀和投掷速度接口。运行的三个设置依次为 `wh_deploy_animation_speed=-1`、`wh_double_pistol_cycle_rate=0`、`wh_use_incap_cycle_cvar=1`。 |
| `Witch_Target_patch.smx` | 修复女巫选择追击目标相关问题。 |
| `command_buffer.smx` | 修复命令和 ConVar 缓冲区过满的问题。 |
| `accelerator_local.smx` | 2.7.1，为 Accelerator 本地转储提供查看和处理命令。 |
| `edictoverflowprevention.smx` | 避免地图实体过多达到引擎上限后崩服。 |
| `l4d2_acid_damage_fix.smx` | 修正口水伤害或覆盖范围异常。 |
| `l4d2_ellis_hunter_bandaid_fix.smx` | 修复 Ellis 遭 Hunter 扑倒时的动画异常。 |
| `l4d2_getup_fixes.smx` | 修复受控后起身、恢复动作的多种问题。 |
| `l4d2_stagger_claw_fix.smx` | 1.0.0，过滤 AI 普通特感硬直时的爪击输入。 |
| `l4d2_healthbuffer_fix.smx` | 修复临时血量较大时的显示问题。 |
| `l4d2_inputkill_block.smx` | 拦截有问题的实体 Kill 输入。 |
| `l4d2_jockey_hitbox_fix.smx` | 修复 Jockey 的命中箱。 |
| `l4d2_ladder_patch.smx` | 修复梯子相关的专用服务器崩溃。 |
| `l4d2_parseline_fix.smx` | 修复 CFG 中文注释引起的解析和控制台刷屏。 |
| `l4d2_source_keyvalues.smx` | 为其他插件提供原生 KeyValues 操作接口。 |
| `l4d2_spit_spread_patch.smx` | 修复 Spitter 酸液扩散相关行为。 |
| `l4d2_transition_info_fix.smx` | 修复换章时的玩家状态传递问题。 |
| `l4d2_vocalizebasedmodel.smx` | 让角色语音匹配实际使用的模型。 |
| `l4d2_weapon_drop_glow_fix.smx` | 修复武器掉落后的高亮状态。 |
| `l4d2_witch_damage_fix.smx` | 修复高血量生还者被女巫攻击时的伤害异常。 |
| `l4d_death_weapon_respawn_fix.smx` | 修复死亡后武器重置或重生相关的问题。 |
| `l4d_fix_common_shove.smx` | 修复推不开蹲下、摔倒或刚落地的普通感染者。 |
| `l4d_fix_deathfall_cam.smx` | 修复高处摔死时的视角。 |
| `l4d_reload_fix.smx` | 修复修改最大弹匣后换弹动作异常。 |
| `l4d_use_priority.smx` | 调整按使用键时交互对象的优先级。 |
| `l4d_revive_reload_interrupt.smx` | 修复救人和换弹互相打断时的动作异常。 |
| `l4d_tongue_float_fix.smx` | 修复 Smoker 舌头拉人时浮空异常。 |
| `lagpreventor.smx` | 针对某些三方图的异常出包或卡延迟问题提供处理。 |
| `left4dhooks.smx` | 给其他 L4D2 插件提供引擎钩子和游戏原生函数。 |
| `lfd_both_fixSG552.smx` | 修正 SG552 在不同 Tick 下的开火行为。 |
| `sourcescramble_manager.smx` | 管理 SourceScramble 的引擎内存补丁配置。 |
| `transition_restore_fix.smx` | 修复换章后恢复装备、状态时的错误。 |
| `witch_prevent_target_loss.smx` | 修复女巫追击中丢失有效目标的问题。 |

## 引擎扩展和运行依赖

| 组件 | 用途 |
|---|---|
| Metamod:Source 1.12.0-dev+1219、SourceMod 1.12.0.7220、SourcePawn JIT | 加载扩展和运行 SourceMod 插件 |
| L4DToolZ | 提供连接槽位和引擎 Tick 解锁。正式进程已映射 `addons/l4dtoolz.so` |
| Stripper 1.2.2 | 按配置调整地图实体 |
| Actions 4.0.1、BinHooks 10.0.0.0、CollisionHooks 0.2 | 提供 AI 动作、函数和碰撞接口 |
| DHooks、SDKHooks、SDKTools、BinTools | 为插件提供引擎钩子与调用接口 |
| SafeProxy 1.1.1-git10-28789f5 | 按客户端覆盖网络属性，供个人 HUD 等功能使用 |
| Source Scramble 0.7.1 | 管理由插件应用的引擎运行时补丁 |
| Client Preferences、SQLite、Regex、Top Menus | 偏好、存储、文本匹配和菜单接口 |
| Automatic Updater、Webternet | 更新和 HTTP 支持 |
| Accelerator 2.7.1-manual | 本地保存崩溃转储，通过 `accelerator_local.smx` 提供转储查看命令 |

### 崩溃诊断

`configs/core.cfg` 中 Accelerator 的 `MinidumpMode=local`，处理后保留原始转储。路径为 `/var/lib/l4d2/server/left4dead2/addons/sourcemod/data/dumps`。`l4d2.service` 通过 `50-accelerator-local.conf` 将 32 位系统 `libstdc++.so.6` 和 `libgcc_s.so.1` 只读绑定到游戏进程使用的 `bin/`，游戏原库仍在磁盘上。控制台 `sm_dump_list` 可查看待处理转储。
