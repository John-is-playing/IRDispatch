# Changelog / 更新日志

## v0.4.30

### 中文
- **修复地图黑块的真正根因**（诊断确认）：服务端在区块**尚未填充完成**时就采样并回送了全 -1 的**空数据**，还把它记入"已采样集"——客户端缓存了这片空数据且不再请求 → 该片**永久黑块**。现在服务端必须等区块 `isLoaded()`（地形已生成）才采样，且**只回送有有效内容的片**；空内容留在队列等重试。客户端也不再缓存空数据，双向保证补片机制能把它补上。
- 大视口（4000+ 片）填充提速：每 tick 强制加载 2→4 个区块、采样回送 8→16 片；请求超时 30 秒→180 秒（此前大视口会因超时丢弃大量片，那些片永远补不回来）。
- remote `map_debug` 增加服务端"已采样集"与"空内容回送"计数，便于继续诊断。

### English
- **Fixed the real cause of the map's black tiles** (confirmed by diagnostics): the server sampled and replied with **all -1 empty data** while the chunk was **not yet fully populated**, and recorded it in the "sampled" set — the client cached that empty tile and never requested it again, making the tile **permanently black**. The server now waits for `Chunk.isLoaded()` (terrain generated) before sampling and **only replies tiles that actually contain data**; empty tiles stay queued for retry. The client likewise refuses to cache empty data, so the backfill mechanism can always replace it.
- Faster filling for large viewports (4000+ tiles): 2→4 chunks force-loaded per tick, 8→16 tiles sampled per tick, and request timeout 30s→180s (large viewports previously timed out and dropped many tiles, which could never be recovered).
- remote `map_debug` now also reports the server-side sampled set and empty replies for further diagnosis.

## v0.4.29

### 中文
- **修复地图仍有大片黑块**：诊断发现服务端采样与客户端回送都正常（256 片全部往返成功），但视口在 1.05 像素/格下覆盖约 **2772 个区块片**，而客户端此前"每片一个请求包 + 每次刷新最多 64 片"——永远追不上视口大小，地图只能填满前一小块。现在改为**视口模式**：刷新时**一个包**上报整个视口边界，服务端按视口把缺失的片全部排队（限流渐进加载/采样）。
- **补片机制**：客户端每 2 秒重报一次视口，服务端用"已采样集"去重后只补尚未采样到的片 → 被队列溢出/超时丢弃的片也会补回，不会留下永久黑块。
- 服务端采样队列上限 512 → 4096，足够覆盖大视口。

### English
- **Fixed large black areas still on the map**: diagnostics showed server sampling and client replies were both fine (all 256 tiles round-tripped), but at 1.05 px/block the viewport spans about **2772 chunk tiles**, while the client previously sent "one request packet per tile, at most 64 tiles per refresh" — it could never keep up with the viewport, so only a small corner ever filled. Now it uses **viewport mode**: a single packet reports the whole viewport bounds and the server queues every missing tile (loading and sampling throttled).
- **Tile backfill**: the client re-reports the viewport every 2 seconds and the server de-duplicates with a "sampled" set, so only tiles not yet sampled are queued — tiles dropped by queue overflow or timeout get retried, leaving no permanently black tiles.
- Server sampling queue cap raised 512 → 4096, enough for large viewports.

## v0.4.28

### 中文
- **修复地图黑块剩余原因**：① 客户端颜色缓存原为普通 `HashMap`，却被网络线程（写入回送）与渲染线程（读取）同时访问 → 数据竞争，轻则丢数据（黑块）重则崩溃，现改为 `ConcurrentHashMap`；② 服务端队列溢出/超时丢弃请求后，客户端已把该片标记为"已请求"永不重发 → 该片**永久黑块**，现改为超时（8 秒未回送）自动重试。
- **新增 remote 调试命令**：`map_debug` 返回地图快照子系统的服务端与客户端计数（票据状态、强制加载区块数、待采样队列、已回送/丢弃片数、已请求/已缓存片数、重试次数），用于定位"不渲染"卡在哪一环；`map_probe` 对指定区域逐格报告"区块是否加载/顶面 y/颜色"，用于定位服务端采样为何失败。
- 修掉一处编辑引入的笔误与缺失导入。

### English
- **Fixed remaining black blocks**: ① the client color cache was a plain `HashMap` accessed concurrently by the network thread (writing replies) and the render thread (reading) → data race, losing data (black blocks) or crashing; now a `ConcurrentHashMap`. ② When the server dropped a request (queue overflow/timeout) the client had already marked that tile as requested and never re-sent it → the tile stayed **permanently black**; now requests are retried automatically after an 8-second timeout.
- **New remote debug commands**: `map_debug` returns server- and client-side counters for the map snapshot subsystem (ticket state, force-loaded chunk count, pending queue, sampled/dropped tiles, requested/cached tiles, retries) to pinpoint where rendering stalls; `map_probe` reports per-cell "chunk loaded / top Y / color" for a region to diagnose why server-side sampling fails.
- Fixed an editing typo and a missing import.

## v0.4.27

### 中文
- **修复地图始终不渲染的真正根因**：服务端采样的颜色原先存为 `0xFF000000 | color`，高位置 1 使 Java int 变成**负数**，而客户端用 `>= 0` 判断"有无快照"，于是把**真实颜色当成未知丢弃**，只剩黑块——所以无论怎么调都不生效。现在颜色按 `0xRRGGBB` 存（正数），`-1` 专表"未知"。
- **修复地图打开后游戏卡死**：地图放大后视口可覆盖上千区块，服务端一次性强制加载全部区块会让区块提供器在同一 tick 批量加载，直接把服务端卡死（"Can't keep up! Running 2104ms behind, skipping 42 tick(s)"，日志停摆十几分钟）。现在服务端每 tick 最多新加载 2 个区块、最多回送 8 个片，地图**渐进铺满**（这正是"实时渲染"该有的样子）。
- 客户端只请求**本地未加载**的区块片（本地已加载的用精确贴图渲染），单次刷新最多发 64 个请求，避免网络包洪峰。

### English
- **Fixed the real cause of the map never rendering**: server-sampled colors were stored as `0xFF000000 | color`, whose high bit makes the Java int **negative**, while the client used `>= 0` to mean "has snapshot" — so **real colors were discarded as unknown** and only black blocks remained, no matter what was changed. Colors are now stored as `0xRRGGBB` (positive), with `-1` reserved for "unknown".
- **Fixed the game hanging when the map is opened**: at high zoom the viewport can cover over a thousand chunks; force-loading them all at once makes the chunk provider load them in a single tick, hanging the server ("Can't keep up! Running 2104ms behind, skipping 42 tick(s)", log stalled for minutes). The server now loads at most 2 new chunks and returns at most 8 tiles per tick, so the map **fills in progressively**.
- The client now requests only chunks it has not loaded locally (locally loaded ones render with exact textures), capped at 64 requests per refresh to avoid network flooding.

## v0.4.26

### 中文
- **修复模组加载即崩溃**（v0.4.25 引入）：地图快照服务用 `FMLServerStoppingEvent` 作为 `@SubscribeEvent` 参数释放票据，但该事件继承自 `FMLStateEvent`→`FMLEvent`，**不是** Forge 的 `Event` 子类，Forge 在注册时直接抛 `IllegalArgumentException`（"has @SubscribeEvent annotation, but takes a argument that is not an Event class"）——游戏进不了主菜单就崩溃。现在改用合法的 `WorldEvent.Unload`（世界卸载时释放票据）。

### English
- **Fixed crash on mod load** (introduced in v0.4.25): the map snapshot service used `FMLServerStoppingEvent` as its `@SubscribeEvent` parameter to release tickets, but that event extends `FMLStateEvent`→`FMLEvent`, which is **not** a Forge `Event` subclass — Forge throws `IllegalArgumentException` at registration ("has @SubscribeEvent annotation, but takes a argument that is not an Event class"), crashing the game before the main menu. Now it uses the valid `WorldEvent.Unload` (tickets released when the world unloads).

## v0.4.25

### 中文
- **修复地图渲染崩溃**（v0.4.24 引入）：v0.4.24 在客户端后台线程读世界采样地图颜色，与存档保存并发导致崩溃；同时客户端票据持有 World 引用造成世界泄漏、绑定玩家实体触发 UMC 警告。现在改为**Forge 网络包**方案：客户端只按视口逐片发送采样请求（16×16 一片，视口外不请求，无尺寸上限），服务端在**主线程**用票据强制加载对应区块并采样真实地形颜色后回送，客户端完全不碰世界。
- **地图可渲染到任意倍率**：服务端用票据强制加载视野内任意区块并采样真实地形色回送，客户端未加载区块不再显示黑块；区块尚未就绪时自动排队，加载完成后补采回送。视口平移/缩放时自动卸载离开视野的服务端区块，避免服务端常驻海量区块。
- 票据深度改用 Forge 允许上限 25（原 128 超限被警告）；服务端停止时释放全部票据，避免世界泄漏。

### English
- **Fixed map rendering crash** (introduced in v0.4.24): v0.4.24 sampled map colors from a client-side background thread reading the world, which raced with chunk saving and crashed the game; it also held World references in a client ticket (world leak) and bound the player entity (UMC warning). Now it uses **Forge network packets**: the client only requests samples per visible tile (16×16, nothing outside the viewport, no size limit), and the server force-loads those chunks on the **main thread** and returns real terrain colors — the client never touches the world.
- **Map renders at any zoom level**: the server force-loads any in-view chunk via tickets and samples real terrain colors back, so client-unloaded chunks no longer show as black; tiles not yet ready are queued and sampled once loaded. Panning/zooming auto-unloads server chunks that leave the viewport, avoiding a huge resident chunk set.
- Ticket depth now uses Forge's allowed maximum of 25 (128 was over the limit and warned); all tickets are released on server stop to avoid world leaks.

## v0.4.24

### 中文
- **修复地图放大后停止渲染（超过客户端渲染距离即黑块）**：地图渲染依赖客户端已加载区块，而客户端渲染距离有限（约 8~12 区块）——放大超过该距离后远处区块在客户端为 null → 黑块，服务端强制加载的区块客户端拿不到数据。现在地图区域颜色改由**服务端采样**：单人/集成服直接后台线程采样服务端世界（零配置），专用服务器回退 remote `get_map_snapshot` 命令；客户端未加载区块用服务端采样颜色保底渲染（异步缓存，0.5 秒内填充真实地形色），任意倍率不再黑块。
- 地图周期刷新从 2 秒缩短到 0.5 秒，未加载区块加载完成后地图更快重画。

### English
- **Fixed map stopping to render when zoomed out (black beyond client render distance)**: map rendering depends on client-loaded chunks, but the client render distance is limited (~8–12 chunks) — zooming beyond it leaves distant chunks null on the client → black, and server-side forced chunks aren't available to the client. Map area colors are now sampled **server-side**: single-player/integrated server samples the server world directly on a background thread (zero config); dedicated servers fall back to the remote `get_map_snapshot` command. Client-unloaded chunks render with the server-sampled color as a fallback (async cache, filled with real terrain colors within 0.5s), so no black at any zoom level.
- Map periodic refresh shortened from 2s to 0.5s so freshly loaded chunks redraw sooner.

## v0.4.23

### 中文
- **修复地图未加载区域仍显示黑块**（v0.4.22 遗留）：地图视野区块强制加载用的 NORMAL 票据受服务器"最大游玩票据"上限约束（默认约 200，且被运行中列车的票据占用），导致地图票据申请失败或强制加载被截断，视野区块根本没被加载、黑块不消失。现在改用 **ENTITY 类型票据 + 绑定玩家实体**（"玩家正在加载的区块"语义，不受 mod 票据上限约束），强制加载稳定生效；视野平移/缩放时自动卸载离开视野的旧区块（票据只保留当前视野，防泄漏）；票据申请失败会写一条日志便于排查。

### English
- **Fixed map still showing black for unloaded areas** (left over from v0.4.22): the map's forced chunk loading used a NORMAL ticket, which is capped by the server's "max played tickets" limit (~200 by default, and already consumed by running trains) — so the map ticket failed to be granted or its force-load was truncated, leaving view chunks unloaded and black. Now it uses an **ENTITY ticket bound to the player** ("chunks the player is loading" semantics, exempt from the mod ticket cap), so forced loading works reliably; panning/zooming auto-unloads chunks that leave the view (the ticket keeps only the current view, preventing leaks); a failed ticket request now logs a line for diagnosis.

## v0.4.22

### 中文
- **地图实时渲染未加载区域**：站台编辑器与地图选点器的地图此前只渲染"已加载区块"，视野内未加载区块一律显示深灰黑块（"一片黑"）。现在 GUI 打开期间会自动**强制加载地图可视范围内的区块**（只加载地图范围，不加载更远），区块异步加载完成后地图自动重画，黑块逐渐被真实地形替换——实现"实时渲染未加载地图"。平移/缩放视野时增量加载新进入视野的区块；GUI 关闭时自动释放加载票据（区块回归正常加载规则）。列车渲染仍限制在地图范围内。

### English
- **Real-time rendering of unloaded map areas**: the Platform Editor and Map Picker previously only rendered loaded chunks — unloaded areas in view showed as dark gray blocks ("all black"). Now, while the GUI is open, chunks within the **map's visible range** are force-loaded automatically (only the map range, nothing beyond); as chunks load asynchronously the map redraws and black blocks are gradually replaced by real terrain — achieving "real-time rendering of the unloaded map". Panning/zooming incrementally loads newly visible chunks; closing the GUI releases the loading tickets (chunks return to normal loading rules). Train rendering remains clipped to the map range.

## v0.4.21

### 中文
- **蠕行对位优化（降低蠕动频率）**：此前"距离 bang-bang 油门"（误差>0 油门就在 0↔上限跳变）+ 满刹顿停 + 停稳才重新起步的循环，导致停车点附近一顿一顿高频蠕动。现在改为：低速即进入蠕行（速度目标控制，油门随速度误差平滑收敛到目标蠕行速度，缓慢建立牵引）；到达目标距离后按剩余误差比例制动平滑减速到停；并加 0.15 米滞回防止在边界来回切换。整体连续无顿挫，蠕动频率显著降低。

### English
- **Creep alignment optimized (lower jerk frequency)**: previously the "distance bang-bang throttle" (throttle jumps between 0 and max when error > 0) plus full-brake hard stops and restart-only-when-stopped cycles caused high-frequency jerky creeping near the stop point. Now: creep engages at low speed with velocity-target control (throttle converges smoothly to the target creep speed via speed error, building traction gradually); after reaching the target distance, braking is proportional to the remaining error for a smooth stop; a 0.15 m hysteresis prevents toggling at the boundary. The whole motion is continuous and jerk-free, markedly reducing creep frequency.

## v0.4.20

### 中文
- **进站对标重做（IR 物理 1:1 复刻）**：刹车指令不再用固定减速度（1.0 m/s²）估算，改为按 IR 真实物理计算——车体自重、制鞋摩擦系数、黏着极限、实际坡度、当前缸压全部取自 IR 当前状态（`SimulationState.Configuration`），制动指令反解自"恰好能在剩余里程内停稳"。重车+弱制动不再高估制动能力，消除"刹车过度冲过头"。
- **修复停不下/不对标**：此前到达判定用路径剩余里程，冲过停车点后剩余=0 也判"已到达"，车体停在停车点外侧却被满刹按住不再对位。现在到达判定用直线距离（收紧到 ~1 格内），停稳但够不到停车点时**少量油门蠕行对位**（推进或折返，方向由换向器决定）——这是"必要时才启用油门"：刹车已全开也无法到达时才用牵引挪过去。另加 3 秒兜底防卡死。
- 滑行保护/黏着上限/缸压充风延迟补偿在 IR 物理指令下继续生效；打滑判定按 IR 原式（黏着力超极限 → 动摩擦退化）。

### English
- **Station alignment reworked (1:1 replica of IR physics)**: braking commands are no longer estimated from a fixed deceleration (1.0 m/s²). They are now computed from IR's real physics — car mass, brake-shoe friction coefficient, adhesion limit, actual grade, and current brake-pipe pressure all read from IR's live state (`SimulationState.Configuration`); the brake command is inverted from "stop exactly within the remaining distance". Heavy trains with weak brakes no longer over-estimate braking capability, eliminating "over-braking and overshooting".
- **Fixed "can't stop / can't align"**: the arrival check previously used remaining path distance — overshooting the stop point made it 0 and counted as "arrived", leaving the train held by full brake outside the mark. Arrival now uses straight-line distance (tightened to ~1 block); when stopped but short of the stop point, a **small throttle creep** moves it onto the mark (forward or back, direction via the reverser) — this is the "throttle only when necessary" case: used only when brakes fully open still cannot reach it. A 3-second fallback prevents deadlock.
- Slide protection / adhesion cap / brake-pipe lag compensation remain active under the IR-physics command; slide detection follows IR's formula (brake force beyond adhesion limit → kinetic-friction fallback).

## v0.4.19

### 中文
- 修复**道岔主支路间拓扑断裂**（v0.4.18 回归）：上一版为防伪边加的"只允许段端点互缝"限制误伤了正常连接——主路与支路是不同轨道物件，在道岔根部分叉处靠相邻缝合连接，端点限制把这种缝禁了，导致主支路间无连边、寻路失败（表现为"无法规划铁路路径"）。现在恢复相邻缝合主导，防伪边只抑制同一道岔两条弯支线重叠区的互缝，不再影响主支路/跨段连接。

### English
- Fixed **topology break between turnout main and branch tracks** (v0.4.18 regression): the previous "sew only at segment endpoints" anti-shortcut restriction also blocked legitimate connections — the main track and the branch are different track objects joined by proximity sewing at the turnout root, and the endpoint restriction forbade that seam, leaving no edge between them and making pathfinding fail ("no route found"). Proximity sewing is restored as the primary mechanism; the anti-shortcut now only suppresses sewing between the two turn branches of the same turnout, without affecting main/branch or cross-segment connections.

## v0.4.18

### 中文
- **修复自动模式下道岔切不了方向**：旧版本（≤0.4.14）曾用"逻辑绑定"直接强制 IR 道岔，该强制态随存档持久化且**优先于红石**——升级后强制态一直残留，道岔盒的红石被压住，自动模式怎么翻都不生效。现在道岔盒驱动红石时会顺带清除关联道岔的残留强制态，红石通道恢复生效（老存档自动修复）。
- **道岔红石持续校验**：路径动作不再"切一次就不管"。列车在道岔附近时持续核对红石输出与需求方向，红石被外部改动（手动切/盒被破坏重放）后下一 tick 自动重新驱动。
- **寻路不再产生"捷径伪边"**：跨段缝合现在只允许发生在轨道段与段的真正衔接处（端点），禁止在轨道中部/道岔重叠区缝边——此前环线/并行线节点密集时会缝出物理上不连贯的捷径，导致"不选最近路/环线绕远"。
- **无盒转弯加绕行代价**：兜底放行无盒道岔的弯支线时加权重，优先走有盒/直行路径，不再绕远从别的道岔转回去。
- **铁路破坏后线路网立即刷新**：监听 IR 轨道方块的破坏/放置事件与道岔盒的增删，立即失效线路网缓存；缓存兜底过期时间从 30 秒缩短到 5 秒。此前只有"寻路失败/长时间无进展"才重建，铁路破坏但列车还能沿旧路径走一段时始终用旧拓扑。

### English
- **Fixed auto-mode turnouts not switching**: old versions (≤0.4.14) used "logical bindings" to force IR turnouts directly; that forced state persists across saves and **takes priority over redstone** — after upgrading it lingers, suppressing the box's redstone so auto-mode flips never take effect. The box now clears the linked turnout's lingering forced state when driving redstone, restoring the redstone channel (old saves self-heal).
- **Continuous redstone verification**: route actions no longer "switch once and forget". While a train is near a turnout, the engine keeps verifying redstone output against the required direction; if redstone is changed externally (manual switch / box broken and re-placed), it re-drives on the next tick.
- **No more "shortcut" phantom edges in pathfinding**: cross-segment sewing now only happens at real segment junctions (endpoints), forbidding seams mid-track or in turnout overlap zones — previously dense loop/parallel-line nodes could be sewn into physically inconsistent shortcuts, causing "not taking the nearest route / loops going the long way".
- **Detour cost for box-less turns**: the fallback that allows box-less turnout branch edges now adds weight, preferring boxed/straight routes instead of looping back through another turnout.
- **Rail network refreshes immediately after track damage**: listens for IR rail block break/place events and switch-box add/remove to invalidate the network cache instantly; the cache fallback expiry is shortened from 30s to 5s. Previously only "pathfinding failure / long no-progress" triggered a rebuild, so a damaged track still used the old topology while a train could coast along the old path.

## v0.4.17

### 中文
- **进站对标重做（纯刹车对标）**：接近停车点不再"油门拉满→刹车"交替对标。现在分三段：远处巡航拉满油门尽快达到限速；进入近站区（60 格内）先收油门滑行（惰行进站观感），需要制动时连续给刹车；**仅当刹车完全打开仍无法在剩余里程内停稳**（下坡/逆坡/黏着极限）才少量油门兜底，且接近停车点 2 格内禁用兜底防振荡。物理模拟靠前/靠后时按实际距离/速度实时加减刹车。
- **站台进站限速（可配置）**：站台配置器新增「进站限速」按钮（阶梯档位 60/40/25/15/清除），列车**进入车站选框**（未框选时退化为站台区间）即自动把运行限速压到目标站台配置的进站限速，为纯刹车对标预留减速距离。未配置则沿用调度/运单限速。
- 反馈式制动保留：缸压充风延迟补偿、车轮滑行保护、黏着上限在纯刹车区同样生效。

### English
- **Station approach reworked (pure-brake alignment)**: approaching the stop point no longer alternates "full throttle → brake". Now three phases: full throttle while cruising far away to reach the speed limit; within 60 blocks of the stop point, coast first (realistic glide-in), then apply continuous braking when needed; **throttle is only used as a last-resort assist when brakes fully open still cannot stop within the remaining distance** (downhill / adverse grade / adhesion limit), and it is disabled within 2 blocks of the stop point to prevent oscillation. Braking is continuously adjusted from actual distance/speed when the physics sim runs long or short.
- **Configurable platform approach speed limit**: the Platform Editor gains an "approach speed limit" button (steps 60/40/25/15/clear). When a train **enters the station selection region** (falls back to the platform region if the station has no region), its running speed limit is clamped to the target platform's configured value, reserving braking distance for pure-brake alignment. Unconfigured platforms keep the dispatch/waybill limit.
- Feedback braking retained: brake-cylinder lag compensation, wheel-slip protection, and adhesion cap all still apply in the pure-brake zone.

## v0.4.16

### 中文
- 修复**道岔控制盒误报缺失**：路径动作建航点时误把 IR 道岔主方块坐标当作道岔盒位置，而道岔盒实际贴在分支轨道旁（坐标不同），导致引擎按主方块坐标找盒必然找不到、明明有盒却提示"控制盒缺失"。现在经道岔盒管理器反查真实盒位置，正常驱动红石切换。
- 新增**道岔盒管理器界面**：调度台新增「道岔盒管理」按钮，列出世界内全部已加载的道岔控制盒（位置 / 模式 / 红石输出 / 关联 IR 道岔），支持点选**删除失效或不再需要的盒**、一键刷新。

### English
- Fixed **false "Switch Control Box missing" warnings**: route actions used the IR turnout main-block coordinates as the box position, but the box is actually placed next to the turnout branch track (different coordinates), so the engine looked for a box at the wrong position and always failed even when a box exists. The real box position is now resolved via the Switch Box Manager, and redstone switching works normally.
- Added a **Switch Box Manager screen**: a new "Switch Box Manager" button on the Dispatch Desk lists every loaded Switch Control Box in the world (position / mode / redstone output / linked IR turnout), with click-to-select **delete for broken or unwanted boxes** and one-click refresh.

## v0.4.15

### 中文
- **道岔逻辑重做**：现在世界里只有「道岔控制盒」这一种道岔控制手段，全部由新增的**道岔盒管理器**统一登记与驱动。调度引擎不再直接驱动 IR 原生道岔，只通过道岔盒输出红石信号（有红石=转弯，无红石=直行）控制道岔。
- **移除逻辑绑定**：删除"道岔配置器"物品及其界面、逻辑绑定注册表——不再需要（也不允许）在无实体盒的情况下绑定 IR 道岔。寻路与路径动作只认实体道岔盒；被手动固定的盒尊重手动控制，缺失的盒按 IR 原生状态通行并提示补放。
- 道岔盒的使用方式不变：紧贴 IR 道岔分支轨道放置，右击配置直行 / 转弯 / 自动；自动模式由自动路线翻转红石。

### English
- **Turnout logic reworked**: the world now has only one kind of turnout control — the **Switch Control Box**, all managed by the new **Switch Box Manager**. The dispatch engine no longer drives the IR native turnout directly; it controls turnouts only through the box's redstone output (powered = turn, unpowered = straight).
- **Logical bindings removed**: the "Switch Configurator" item and its GUI, plus the logical-binding registry are gone — binding an IR turnout without a physical box is no longer supported (or allowed). Pathfinding and route actions now recognize physical boxes only; manually fixed boxes are respected, and a missing box lets the turnout pass in its IR native state with a hint to place one.
- Switch Control Box usage is unchanged: place it next to an IR turnout branch track, right-click to set straight / turn / auto; auto mode has its redstone flipped by the automatic route.

## v0.4.14

### 中文
- 修复**道岔转弯路径无法规划**（"未找到通往目标的铁路路径"）：寻路判定道岔是否受控时，只扫描世界里的实体道岔控制盒方块，**完全忽略了道岔配置器建立的逻辑绑定**——即使已绑定道岔，转弯支线仍被判为"无控制盒、不可通行"，导致经道岔转弯前往站台必然失败。现在逻辑绑定一并参与判定（实体盒优先，逻辑绑定补空缺）。
- 修复远程控制接口 `get_railnet` 崩溃（NullPointerException）：拓扑快照给原始数值字段传了空值导致装箱异常，现改用 0 表示"无"。

### English
- Fixed **turnout paths failing to plan** ("no route found to target"): when deciding whether a turnout is controllable, pathfinding only scanned physical Switch Control Box blocks in the world and **completely ignored logical bindings created by the switch configurator** — so even with a bound turnout, the turn branch was still judged "uncontrolled, not passable", making any trip requiring a turn fail to plan. Logical bindings now participate in the decision (physical boxes take priority, logical bindings fill the gaps).
- Fixed a crash (NullPointerException) in the remote control `get_railnet` endpoint: the topology snapshot passed a null value into a primitive numeric field, causing a boxing exception; it now uses 0 to mean "none".

## v0.4.13

### 中文
- 修复**道岔配置器手动控制无效**（绑定/切方向后道岔没响应）。根因：绑定与模式变更只写 NBT 持久化、从不驱动世界，道岔实际状态不变。现在绑定与切方向**立即驱动 IR 原生道岔** `setSwitchForced`（直行/转弯即时生效，自动模式清除强制态交给自动路线）。
- **道岔配置器改为独立物品**（"道岔配置器"，手持右键打开），不再作为调度台分页按钮——调度台界面已拥挤，配置器是低频工具，独立物品更顺手。调度台上的「道岔配置」按钮已移除。

### English
- Fixed **the switch configurator's manual control not taking effect** (switch didn't respond after binding / changing direction). Root cause: binding and mode changes only wrote NBT persistence and never drove the world, so the turnout's actual state was unchanged. Binding and direction changes now **immediately drive the IR native turnout** via `setSwitchForced` (straight/turn apply instantly; auto mode clears the forced state for the automatic route).
- **The switch configurator is now a standalone item** (right-click while held to open), no longer a Dispatch Desk pagination button — the desk UI was already crowded, and the configurator is a low-frequency tool better suited to a dedicated item. The "道岔配置" button on the desk has been removed.

## v0.4.12

### 中文
- 修复彩蛋纪念页（"What is vX.Y"）文字**溢出屏幕**：内容较长时文字会画到 GUI 之外。现在内容区按可视宽度自动折行，并用裁剪（scissor）绘制，只显示可视区域。
- 纪念页新增**滚动翻页**：鼠标滚轮滚动（每次 3 行）、右下角「▲」「▼」按钮整屏翻页、左下角显示当前页码（如 "2/4 页 · 滚轮滚动"）。

### English
- Fixed the version memorial page ("What is vX.Y") text **overflowing the screen**: long content used to be drawn outside the GUI. The content area now auto-wraps to the visible width and is drawn with a scissor clip, showing only the visible region.
- Added **scrolling / paging** to the memorial page: mouse wheel scrolling (3 lines per notch), "▲"/"▼" buttons for full-page turns in the bottom-right corner, and a page indicator (e.g. "page 2/4 · scroll with wheel") in the bottom-left.

## v0.4.11

### 中文
- 修复**区块加载看似无效**：线路网（RailNet）只扫描已加载区块的轨道，而它的缓存有效期为 600 tick（30 秒），**大于寻路重试窗口（250 tick / 12.5 秒）**——区块虽被强制加载，缓存却一直不失效，寻路始终看到"加载前"的旧拓扑，重试必然失败。
  - 新强制加载区块时立即使线路网缓存失效（`RailNet.invalidate`）；
  - 寻路重试时强制重建线路网（忽略缓存），确保看到刚加载的轨道。
- 修复误报"轨道被破坏或改变"：原先一旦判定无进度就直接取消任务；现在先**重新寻路**（强制重建拓扑）——轨道被改动或区块刚加载导致旧路径失效时，重新寻路成功即可继续行驶；只有重新寻路也失败才判定为不可达并取消任务。

### English
- Fixed **chunk loading appearing ineffective**: the rail network (RailNet) only scans tracks in loaded chunks, and its cache TTL is 600 ticks (30 s) — **longer than the pathfinding retry window (250 ticks / 12.5 s)**. Chunks were force-loaded but the cache never invalidated, so pathfinding kept seeing the pre-load topology and retries always failed.
  - Newly force-loaded chunks now immediately invalidate the rail network cache (`RailNet.invalidate`);
  - Pathfinding retries now force a rebuild of the rail network (ignoring cache) so freshly loaded tracks are visible.
- Fixed the false "track broken or changed" report: it previously cancelled the task as soon as no-progress was detected; now it **re-plans first** (forcing a topology rebuild) — when the track was changed or chunks were just loaded and the old path is stale, a successful re-plan lets the train continue; only if re-planning also fails is it treated as unreachable and the task cancelled.

## v0.4.10

### 中文
- 新增**道岔配置器**（调度台「道岔配置」按钮）：管理道岔逻辑绑定——无需在世界上放置实体道岔控制盒方块。对准 IR 道岔节点点「绑定视线道岔」即可；列表显示全部绑定，可选中改模式（自动/直行/转弯）或解绑。
- 调度引擎路径动作新增**逻辑绑定回退**：无实体控制盒时，直接驱动 IR 原生道岔 `setSwitchForced`（STRAIGHT/TURN），无需实体方块。解决"为了铁路线布置而破坏道岔盒方块被视为无效道岔寻路失败"。实体盒仍可用（红石优先），逻辑绑定是替代/回退。
- 修复道岔控制盒缺失提示**刷屏**：去重键从 `wpIndex`（随 plan 重建变化）改为道岔主方块坐标（稳定），同一缺失盒只提示一次。
- 绑定持久化到存档（`irdispatch_switch_bindings.dat`），重启/加载后保持。

### English
- Added a **switch configurator** (Dispatch Desk "道岔配置" button): manages logical switch bindings — no need to place a physical Switch Control Box block in the world. Aim at an IR switch node and click "Bind Viewed Switch"; the list shows all bindings, selectable to change mode (Auto/Straight/Turn) or unbind.
- The dispatch engine's path actions now have a **logical-binding fallback**: when no physical control box exists, it drives the IR native turnout via `setSwitchForced` (STRAIGHT/TURN) directly, no entity block needed. This solves "breaking the switch box block for track layout being treated as an invalid switch causing pathfinding failure". Physical boxes still work (redstone priority); logical binding is the alternative/fallback.
- Fixed switch-box-missing notice **spam**: the dedup key changed from `wpIndex` (varies across plan rebuilds) to the switch's main block coordinate (stable), so the same missing box is noticed only once.
- Bindings persist to the save (`irdispatch_switch_bindings.dat`), kept across restart/load.

## v0.4.9

### 中文
- **道岔控制盒改为不完整方块（类似拉杆的细柱碰撞箱）**：列车模型从旁边经过不再撞碎道岔盒；道岔盒仍紧贴 IR 轨道方块（相邻），红石照常驱动道岔，只是物理碰撞体缩小到中心细柱。模型同步改为细柱渲染。
- **道岔盒被破坏/删除/手动固定不再误触发停车等待**：IR 道岔无红石自然回落直行（SwitchState.NONE→STRAIGHT），放行走完即可，只提示一次"道岔按 IR 原生/固定方向通行"。补放控制盒或改回自动模式后，后续路径动作重新驱动。此前 v0.4.7 的"停车等待"会因玩家故意删除道岔盒而错误锁住列车。
- **调度台界面布局修复**：底部按钮重排为清晰 4 行（任务控制/手动控制/岔路控制/虚拟列车），消除重叠与裁切；窗口加宽加高（420×250 → 470×286）；道岔盒/虚拟列车状态面板移到左侧列表下方空白区，不再压在底部按钮上。

### English
- **Switch Control Box changed to an incomplete block (lever-like thin-column collision box)**: train models passing by no longer break the box; the box still sits adjacent to the IR rail block so redstone still drives the turnout — only the physical collision body is shrunk to a central thin column. The model is updated to match the thin-column rendering.
- **Deleting/breaking/manually-fixing the switch box no longer falsely triggers stop-and-wait**: an IR turnout with no redstone naturally falls back to straight (SwitchState.NONE→STRAIGHT), so the train simply passes through with a one-time notice "turnout passes in IR-native/fixed direction". Re-placing the box or switching back to Auto re-drives it. The previous v0.4.7 "stop-and-wait" wrongly locked the train when a player deliberately deleted the box.
- **Dispatch Desk layout fixed**: bottom buttons rearranged into a clean 4 rows (task control / manual control / switch control / virtual train), eliminating overlap and clipping; window widened and enlarged (420×250 → 470×286); switch-box / virtual-train status panels moved to the blank area below the left train list, no longer sitting on top of the bottom buttons.

## v0.4.8

### 中文
- 新增**反馈式制动控制**（A 方案）：速度环不再只发"开环制动指令"，而是读取 IR 原生真实物理量闭合控制环——
  - **制动缸充风延迟补偿**：读 `getBrakePressure()`（IR 的 `SimulationState.brakePressure` 同步量，随充排风渐变）。长编组尾部充风慢，指令已满但缸压落后时额外加指令（差距越大补得越多，上限 +0.3），避免"指令满而实际制动力不足"导致制动距离偏长。
  - **黏着上限（防滑保护）**：读 `slipCoefficient()`（天气修正黏着：干 0.5 / 雨 ×0.6 / 雪 ×0.4），制动指令比例不超过黏着极限（adhesion/0.5），防止超越黏着抱死滑行（擦伤轨面、制动距离剧增）。
  - **滑行保护**：读 `isSliding()`（IR 原生车轮滑行标记），检测到滑行时立即缓解制动（×0.4），滑行驶消后逐步恢复指令（+0.05/tick），避免抱死擦伤与反复满制动。
- 长编组适配：缸压补偿天然覆盖长编组充风延迟（尾部缸压落后越多，补偿越强）；黏着/滑行保护对整列编组生效。
- 与 IR 原生物理**零冲突**：只读 IR 状态做补偿，不自建延迟/滑行模型，不覆盖 IR 的 `SimulationState`。

### English
- Added **feedback-based brake control** (Option A): the speed governor no longer only issues "open-loop brake commands" — it reads IR's native physical state to close the control loop:
  - **Brake-cylinder charge-lag compensation**: reads `getBrakePressure()` (IR's `SimulationState.brakePressure` sync value, which ramps with charge/exhaust). On long consists the rear cars charge slowly; when the command is full but cylinder pressure lags, extra command is added (more gap → more boost, capped at +0.3), avoiding "command full but actual brake force insufficient" leading to longer braking distance.
  - **Adhesion ceiling (anti-skid)**: reads `slipCoefficient()` (weather-modified adhesion: dry 0.5 / rain ×0.6 / snow ×0.4); brake command ratio is capped at the adhesion limit (adhesion/0.5) to prevent exceeding adhesion and locking wheels into a slide (rail scuffing, dramatically longer braking distance).
  - **Slide protection**: reads `isSliding()` (IR's native wheel-slide flag); when a slide is detected, braking is immediately released (×0.4), then the command is gradually restored after the slide clears (+0.05/tick), avoiding wheel lock-up scuffing and repeated full braking.
- Long-consist adaptation: cylinder-pressure compensation inherently covers long-consist charge lag (the more the rear pressure lags, the stronger the boost); adhesion/slide protection applies to the whole consist.
- **Zero conflict** with IR native physics: only reads IR state for compensation, does not build its own delay/slide model, does not override IR's `SimulationState`.

## v0.4.7

### 中文
- 道岔控制盒失效处理改为**停车等待**（替代 v0.4.6 的"跳过并继续"）：控制盒丢失或被手动固定为冲突方向时，拉满制动停车等待，**绝不放行未经设置的道岔**——杜绝"列车通过未设道岔"导致的调度错误（走错股道/脱轨）。控制盒补放或改回自动模式后，下一 tick 自动重新驱动并恢复行驶，无需重新指派任务。
- 提示去重保留：同一列车同一道岔问题只广播一次；任务取消/重新指派时自动清除记录。

### English
- Switch Control Box failure handling changed to **stop-and-wait** (replacing v0.4.6's "skip and continue"): when a box is missing or manually fixed to a conflicting direction, the train applies full brake and waits — it **never proceeds through an unset turnout**, eliminating the dispatch error of "train passing through an unset switch" (wrong track / derailment). Once the box is replaced or set back to Auto mode, it is re-driven on the next tick and driving resumes without re-assigning the task.
- Warning dedup retained: the same train + same switch issue is broadcast only once; records are cleared automatically on task cancel / re-assignment.

## v0.4.6

### 中文
- 修复"找不到道岔控制盒后急刹、任务取消且无法恢复"的问题：控制盒丢失/被手动固定不再取消任务，改为**提示一次并跳过该道岔动作**，列车继续行驶；补放控制盒或改回自动模式后，下一 tick 自动重新驱动，无需重新指派任务。
- 修复"急刹后点击前往站台无效"的问题：重新指派（assign/assignWithRoute/startWaybill）时清除上一任务的残留状态——速度环锁定方向、满制动残留、控制盒提示去重记录。此前急刹留下的满制动会把新任务锁住，表现为点击无反应。
- 提示去重：同一列车同一道岔问题只广播一次，避免每 tick 刷屏；任务取消/重新指派时自动清除记录。

### English
- Fixed "hard-brake and unrecoverable task cancellation when a Switch Control Box is missing": a missing or manually-fixed box no longer cancels the task — it **warns once and skips that switch action**, letting the train continue; once the box is replaced or set back to Auto mode, it is re-driven on the next tick without re-assigning the task.
- Fixed "clicking Go-to-Platform has no effect after a hard brake": re-assignment (assign/assignWithRoute/startWaybill) now clears the previous task's residual state — speed-governor locked direction, residual full brake, and box-warning dedup records. Previously the full brake left by the abort locked the new task, making the click appear to do nothing.
- Warning dedup: the same train + same switch issue is broadcast only once (no per-tick spam); records are cleared automatically on task cancel / re-assignment.

## v0.4.5

### 中文
- 速度环重构为 MTR 式速度剖面，根治"弯道/区间无故减速刹车"与"松刹→加油→再刹"摆动：
  - **全力加速**：未到限速且不在制动区时油门直接拉满，尽快加速到线路限速/车辆极速（旧实现按滞回量渐进加油，迟迟达不到限速）。
  - **进站连续制动**：进入制动区（剩余里程 ≤ 当前速度所需制动距离 v²/(2d)）后，油门 0，按"恰好能在剩余里程内停稳"所需减速度连续给制动；速度越高/剩余越短制动越强，自然减速到停，无停顿、无摆动。
  - **越站策略**：线路太短来不及减速时所需减速度会超过可用减速度，制动自然拉满（允许冲过停车点，停稳后折返对位）——对标 MTR。
  - **移除旧机制**：删除"强制制动区（至少 50% 刹车）"与"制动锁存"（二者是刹车抖动的根因：距离在阈值附近穿越→锁存不释放→持续减速）。
- 超速保护保留：实际速度超过限速 + 滞回时收油门滑行（防下坡/顺风超速），但不主动制动。

### English
- Speed governor refactored to an MTR-style speed profile, fundamentally fixing "unjustified deceleration/braking on curves/sections" and the "release-brake → accelerate → brake-again" oscillation:
  - **Full acceleration**: when below the speed limit and not in the braking zone, throttle goes straight to full, reaching the line speed / vehicle top speed as fast as possible (the old implementation accelerated incrementally with hysteresis and rarely reached the limit).
- **Continuous station braking**: once in the braking zone (remaining distance ≤ the braking distance v²/(2d) for the current speed), throttle is 0 and braking is applied continuously at the deceleration needed to stop exactly within the remaining distance; the higher the speed / the shorter the distance, the stronger the brake — decelerating naturally to a stop with no pause and no oscillation.
  - **Overshoot strategy**: when the line is too short to decelerate in time, the required deceleration exceeds what is available and braking naturally goes to full (allowing overshooting the stop point, then reversing back once stopped) — matching MTR.
  - **Removed old mechanisms**: the "forced braking zone (at least 50% brake)" and the "brake latch" are gone (these were the root cause of brake oscillation: distance crossing the threshold → latch not released → sustained deceleration).
- Overspeed protection retained: when actual speed exceeds the limit + hysteresis, throttle is cut to coast (prevents downhill/tailwind overspeed) but no active braking.

## v0.4.4

### 中文
- 修复真实列车在弯道前无故减速/刹车的问题。根因：速度环在"路径剩余里程不可用"（寻路待重试、红灯信号分支）时回退到**直线距离**，弯道几何会让直线距离非线性突变（弯道内侧骤减），跌破强制制动阈值（约 136 米 @80 km/h）即误触发至少 50% 刹车；弯道过后距离恢复但制动锁存未释放，表现为持续减速。
- 修复：直线距离兜底加**单调约束**——距离只允许因真实前进而减小（每 tick 最多减一个与当前速度成正比的步长），不允许因几何突变骤减；目标切换时自动重置。路径剩余里程（沿轨道累加）不受影响。

### English
- Fixed real trains decelerating/braking without cause before curves. Root cause: when "path remaining distance" is unavailable (pathfinding retry pending, red-signal branch), the speed governor falls back to **straight-line distance**; curve geometry makes straight-line distance change non-linearly (sudden drops on the inside of a curve), which can fall below the forced-braking threshold (~136 m @ 80 km/h) and falsely trigger at least 50% braking; after the curve the distance recovers but the braking latch is not released, causing sustained deceleration.
- Fix: the straight-line fallback now has a **monotonic constraint** — distance may only decrease due to real forward progress (per tick at most a step proportional to current speed), never due to geometric sudden drops; reset automatically when the target changes. Path remaining distance (accumulated along track) is unaffected.

## v0.4.3

### 中文
- 新增开放生态接口（远程控制服务器），让外部用户能围绕 IRDispatch 建自己的导航/调度系统，弥补闭源生态封堵：
  - `get_railnet`：导出线路网拓扑（节点坐标 + 边列表，含道岔/转车台标记），外部可据此自建导航算法（A*/Dijkstra 等）。
  - `plan_route`：用内置寻路算一条路径返回（不执行），外部可预览路径或改用自建算法。
  - `execute_route`：用外部给定的节点路径执行前往站台任务（复用现有站台预约/占用处理/速度环机制）。
  - `get_stations` / `get_platforms`：导出车站与站台几何数据（A/B 区间、停车点、容量、装卸/补给标记）。
  - `get_events`：轮询事件（到站/任务取消/虚拟列车到达），外部可做事件驱动调度。
- 事件采集接入调度引擎关键状态变化点（任务取消、列车到站、虚拟列车到站），滚动缓冲 256 条。
- 修复构建编码问题：javadoc 注释里的 `A*/` 序列被 javac 当作注释结束符导致编译失败；同时 `gradle.properties` 强制 `file.encoding=UTF-8` 避免本机 GBK 默认编码误读中文源码。

### English
- Added open-ecosystem interfaces (remote-control server) so external users can build their own navigation/scheduling systems around IRDispatch, compensating for the closed-source ecosystem lock-in:
  - `get_railnet`: export the rail-network topology (node coordinates + edge list with switch/turntable markers) so external users can build their own navigation algorithms (A*/Dijkstra etc.).
  - `plan_route`: compute a route with the built-in pathfinder and return it (without executing) so external users can preview routes or use their own algorithm.
  - `execute_route`: execute a go-to-platform task using an externally supplied node path (reusing the existing platform reservation/occupancy/speed-governor machinery).
  - `get_stations` / `get_platforms`: export station and platform geometry (A/B regions, stop points, capacity, cargo/fuel flags).
  - `get_events`: poll events (arrival / task abort / virtual-train arrival) so external users can build event-driven scheduling.
- Event collection wired into key scheduler state-change points (task abort, train arrival, virtual-train arrival), rolling buffer of 256 entries.
- Fixed a build encoding issue: the `A*/` sequence inside a javadoc comment was treated by javac as the comment terminator, causing compilation failure; also `gradle.properties` now forces `file.encoding=UTF-8` to avoid the local GBK default encoding misreading Chinese source.

## v0.4.2

### 中文
- 修复远程控制服务器命令返回 `timeout` 的问题。根因：旧实现把命令执行绑死在游戏 tick（`onWorldTick` 里 drain 队列），世界暂停（ESC 菜单 / 加载界面）时 tick 停止，队列永远不被消费，命令超时。
- 现在命令执行脱离游戏 tick：读命令（ping / list_trains / train_status / waybill_list / vtrain_list）在连接线程直接执行；写命令（control / goto / cancel / waybill_* 写操作等）经 `MinecraftServer.addScheduledTask` 分发到主线程 —— 该队列由服务器主循环消费，**不依赖世界 tick**，世界暂停时也能执行。
- 移除旧的 tick 队列（`ConcurrentLinkedQueue` + `drainQueue` 空实现保留兼容）。

### English
- Fixed the remote-control server returning `timeout` for commands. Root cause: the old implementation tied command execution to the game tick (draining a queue in `onWorldTick`); when the world is paused (ESC menu / loading screen) the tick stops, the queue is never consumed, and commands time out.
- Command execution is now decoupled from the game tick: read commands (ping / list_trains / train_status / waybill_list / vtrain_list) run directly on the connection thread; write commands (control / goto / cancel / waybill_* writes, etc.) are dispatched to the main thread via `MinecraftServer.addScheduledTask` — that queue is consumed by the server main loop and does **not** depend on the world tick, so it works while the world is paused.
- Removed the old tick queue (`ConcurrentLinkedQueue`; `drainQueue` kept as a no-op for compatibility).

## v0.4.1

### 中文
- 新增本地远程控制服务器（调试工具，默认关闭）：从外部（网络 / 脚本 / 指针）通过 HTTP 控制游戏端中的真实 IR 列车与调度表，让真实物理模拟可以被外部驱动，不依赖虚拟列车模型是否准确。单人、多人均可。
- 协议：`POST /cmd`，JSON 命令；命令在主线程执行（线程安全），外部线程只负责收发。
- 支持命令：`ping`、`list_trains`、`train_status`、`control`（油门/制动/换向等）、`goto`（前往站台）、`cancel`、调度表 CRUD（`waybill_*`）、虚拟列车（`vtrain_*`）。
- 安全约束（默认全部关闭，需显式开启）：配置 `remoteControl.enabled=true` 才启动监听；默认仅绑定 127.0.0.1（本机）；可选令牌校验；指令 `/irdispatch remote on|off|status` 运行时启停。
- 新增虚拟列车使用教程（Wiki）：三种创建方式（指令 / GUI / 配置批量）、指标日志解读、异常标记排查。

### English
- Added a local remote-control server (debug aid, disabled by default): control real IR trains and the schedule board in the game from outside (network / script / pointer) via HTTP, so the real physics simulation can be driven externally without relying on the virtual-train model being accurate. Works in singleplayer and multiplayer.
- Protocol: `POST /cmd` with JSON commands; commands execute on the main thread (thread-safe), the external thread only sends/receives.
- Supported commands: `ping`, `list_trains`, `train_status`, `control` (throttle/brake/reverser etc.), `goto` (go to platform), `cancel`, schedule CRUD (`waybill_*`), virtual trains (`vtrain_*`).
- Security constraints (all disabled by default, must be explicitly enabled): config `remoteControl.enabled=true` to start listening; binds to 127.0.0.1 (loopback) by default; optional token check; command `/irdispatch remote on|off|status` for runtime toggling.
- Added a virtual-train tutorial (Wiki): three creation methods (command / GUI / config batch), metrics-log interpretation, anomaly-flag troubleshooting.

## v0.4.0

### 中文
- 新增虚拟列车系统（调试辅助）：纯数据列车不生成 MC 实体，自带接近真实的运动学模型（功率牵引、坡道阻力、曲线阻力、黏着极限、制动效率），沿 RailNet 路径自主运行。用于自动复现导航/调度问题（弯道减速、停站蹭行、无法到达等），无需手动驾驶。
- 虚拟列车三种创建方式：指令 `/irdispatch vtrain create`、调度台 GUI 按钮、配置文件批量条目（启动自动创建）。
- 指标采集：每 20 tick 输出速度/加速度/制动/剩余里程到日志，异常自动标记（速度突变/制动抖动/长时间停滞），便于定位导航缺陷。
- 地图标记：隐形虚拟列车在地图选点器/站台编辑器中以黄色菱形 + 车次号可见（配置 `renderVisible=true` 时切换为 IR 模型渲染，本期暂未接入，留作后续）。
- 新增版本专属纪念碑系统：每个小版本（v[x].y）有专属纪念碑，连续点击开发者面板纪念页标题 5 次解锁并授予纪念方块；子版本专属（v0.3.x 只能获取 v0.3 纪念碑，v0.4.x 只能获取 v0.4，跨版本不可获取）；解锁状态持久化到存档。
- 新增大版本升级提示：进入旧版本存档时自动提示"感谢从 x.y.z 版本一路支持的你~我们会继续加油的！本版本：x.y.z"（仅大版本 x.y.0 触发，每存档提示一次）。

### English
- Added the virtual train system (debug aid): data-only trains that spawn no MC entity, with a near-real kinematic model (power traction, grade resistance, curve resistance, adhesion limit, brake efficiency) running autonomously along RailNet paths. Used to automatically reproduce navigation/scheduling issues (curve slowdowns, station creep, unreachable targets) without manual driving.
- Three creation methods for virtual trains: command `/irdispatch vtrain create`, dispatch desk GUI button, and config batch entries (auto-created at startup).
- Metrics collection: speed/acceleration/brake/remaining distance logged every 20 ticks, with automatic anomaly flags (speed jumps / brake flicker / long stalls) to help locate navigation defects.
- Map markers: invisible virtual trains appear as yellow diamonds + train number in the map picker / platform editor (config `renderVisible=true` switches to IR model rendering, deferred to a follow-up).
- Added version-specific memorial system: each minor version (v[x].y) has its own memorial; click the developer panel memorial title 5 times to unlock and receive the memorial block; sub-version exclusive (v0.3.x can only get the v0.3 memorial, v0.4.x only v0.4, cross-version not obtainable); unlock state persisted per save.
- Added major-version upgrade notification: entering an old-save world shows "Thanks for supporting us since version x.y.z~ we'll keep pushing! Current version: x.y.z" (only on major releases x.y.0, once per save).

## v0.3.10

### 中文
- 修复长线路「发车即报无法规划铁路路径 / 没有已加载轨道」并伴随卡顿的问题。根因：寻路失败时会在主线程里跑一个最多 40 轮的阻塞循环，每轮强制重建线路网（全量扫描已加载轨道方块 + 采样 + 缝合），长线路目标在几百米外、区块尚未加载时会卡死主线程数秒；而区块强制加载是 Forge 异步步生效，阻塞循环等不到区块真正加载就放弃，于是线路网里始终没有目标附近的轨道，重试 250 tick 后报错停车。
- 现在寻路改为非阻塞：单次尝试失败只请求走廊区块强制加载，真正的重试交给每 tick 的重试分支（最多 250 tick，约 12.5 秒），期间不阻塞主线程，区块加载完成后自动寻路成功。
- 修复短距离/低速下依旧刹车的问题：近站制动的安全系数从 1.25 降到 1.05（只留少量余量），制动更柔和、更接近「恰好停稳」，不再一进入近站区就满制动。

### English
- Fixed long routes failing to depart with "cannot plan railway path / no loaded tracks", accompanied by lag. Root cause: on a pathfinding failure the code ran a blocking loop of up to 40 rounds on the main thread, each round force-rebuilding the rail network (full scan of loaded track tiles + sampling + stitching). For long routes whose target is hundreds of blocks away with chunks not yet loaded, this froze the main thread for seconds; and since forced chunk loading takes effect asynchronously in Forge, the blocking loop gave up before chunks actually loaded, so the rail network never contained tracks near the target — after 250 retry ticks it aborted with the error.
- Pathfinding is now non-blocking: a single failed attempt only requests forced loading of the corridor chunks, and the real retry is handled by the per-tick retry branch (up to 250 ticks, about 12.5 seconds) without blocking the main thread; once chunks load, pathfinding succeeds automatically.
- Fixed braking that still triggered at short distance / low speed: the near-station braking safety margin was reduced from 1.25 to 1.05 (just a small reserve), making braking gentler and closer to "stopping exactly", no longer full braking as soon as the near-station zone is entered.

## v0.3.9

### 中文
- 修复「斜坡/弯道前减速、通过时反而正常」的问题。根因与坡度、弯道无关：速度环的规划减速度写死为 0.5 m/s²（过小），使 `requiredBrakeDist = v²/(2a)` 在 80 km/h 时达 494 米，强制制动区（×1.1）覆盖 543 米 —— 整段线路通常几百米，于是全程都在「强制至少 50% 制动」里，表现为一直减速。
- 规划减速度改为真实量级 1.0 m/s²：80 km/h 时所需制动距离约 247 米、强制制动区约 272 米，巡航时剩余距离通常大于此值 → 不再全程强制制动 → 正常加速到限速；只有进站前最后一段才触发减速（正确的制动逻辑）。

### English
- Fixed "slowing before ramps/curves, normal while passing through". The cause is unrelated to gradients or curves: the speed governor hardcoded a planned deceleration of 0.5 m/s² (too small), so `requiredBrakeDist = v²/(2a)` reached 494 m at 80 km/h and the forced-braking zone (×1.1) covered 543 m — a whole route is typically only a few hundred metres, so the train spent the entire run in "forced at least 50% braking", appearing to decelerate constantly.
- Planned deceleration is now a realistic 1.0 m/s²: at 80 km/h the required braking distance is about 247 m and the forced-braking zone about 272 m; during cruise the remaining distance is usually larger, so the train no longer brakes constantly and accelerates normally to the limit — only the final approach before a station triggers deceleration (correct braking logic).

## v0.3.8

### 中文
- 修复停站「一步一步往前蹭」的问题。根因：近站区用「蠕行目标速度下限 2 km/h + 油门 0.01/tick 渐进 + 制动锁存」三者叠加，列车迟迟不动、顿挫前进。现在近站区改为连续制动曲线：按「恰好能在剩余距离内停稳」所需减速度连续给制动，速度越高制动越强、越低越弱，自然减速到停。
- 回退 v0.3.7 引入的错误高度判定：`RailInfo.getTrackHeight()` 返回的是轨道模型中 RAIL 组的 Y 最大值（每种轨道类型的常量），不是摆放后的世界高度，无法区分不同高度的轨道，且与采样点相对增量混用会污染缝合判定。高度判定改回方块坐标 y，阈值 1.2 格；连续渐变爬坡仍会缝合（斜坡自然打通），真正的跨线高度差大不缝合。
- 远站巡航油门步进从 0.01 提到 0.02 起步（按档位取整），消除起步「蹭」。

### English
- Fixed stations being approached "step by step" (jerky creep). Root cause: the near-station zone combined a 2 km/h creep-speed floor, a 0.01/tick throttle ramp and a brake latch, so the train lingered then lurched forward. The near-station zone now uses a continuous braking curve: braking force is set continuously from the deceleration needed to stop exactly within the remaining distance — stronger when faster, weaker when slower — easing smoothly to a stop.
- Reverted the incorrect height check introduced in v0.3.7: `RailInfo.getTrackHeight()` returns the max Y of the RAIL group in the track model (a per-track-type constant), not the placed world height, so it cannot distinguish tracks at different heights, and mixing it with sample-point relative deltas corrupted the stitching check. Height checking is back to block-coordinate Y with a 1.2-block threshold; continuous gradient slopes still stitch (slopes stay connected), while real grade crossings with a large height difference do not.
- Far-zone cruise throttle step raised from 0.01 to 0.02 (rounded to notches), removing the start-up "creep".

## v0.3.7

### 中文
- 导航新增真实轨面高度判定，解决不同高度交叉但不相连的轨道被误连的问题。
- 轨道节点现在携带 IR 自己的真实轨面高度（`RailInfo.getTrackHeight()`，来自 `TrackModel.getHeight()`），而不是方块坐标。同一位置不同轨道类型高度不同也能区分。
- 跨段缝合改用「真实轨面高度差 + 局部连续性」判定：高度差超过 1.2 米视为真正的跨线，不缝合；连续渐变爬坡的相邻轨道高度差小，仍会缝合（斜坡轨道自然打通，列车可沿斜坡上下）。
- 斜坡 / 立交场景下导航不再把上下两层轨道当成同一条线路。

### English
- Added true rail-surface height to navigation, fixing disconnected tracks at different heights being wrongly joined.
- Rail nodes now carry IR's own true rail-surface height (`RailInfo.getTrackHeight()`, from `TrackModel.getHeight()`) instead of block coordinates, so even the same location with different track types can be distinguished.
- Cross-segment stitching now uses "true rail-surface height difference + local continuity": a height difference over 1.2 m is treated as a real grade crossing and not stitched; adjacent tracks on a continuous gradient slope have small height differences and are still stitched (slopes stay connected, trains can climb up and down).
- Navigation no longer treats two layers as one line on slope / grade-crossing layouts.

## v0.3.6

### 中文
- 重构运行导航的方向判定，修复环线大弯道「一卡一卡」（油门与刹车来回交替）的问题。
- 根因：旧实现用「实体朝向 vs 路径切线」的点积判断方向与逆行。在弯道上实体朝向并不总等于行进切线方向，导致方向判定反复翻转 → 制动与油门交替。
- 现在：方向只在起步时按几何关系锁定一次，途中只跟随换向器实际状态，不再做朝向判断；弯道不再因此抖动。
- 制动判定改为带锁存的滞回：进入制动区后不会在阈值附近来回穿越，消除「制动→巡航→制动」抖动。

### English
- Refactored the runtime navigation direction logic, fixing the "jerky" behaviour (throttle and brake alternating) on large curves of loop lines.
- Root cause: the old implementation judged direction and wrong-way using a dot product between the entity's facing and the path tangent. On curves the entity facing does not always equal the travel tangent, so the direction judgement kept flipping → brake and throttle alternated.
- Now: direction is locked once by geometry at start-up, then only follows the reverser's actual state; no facing-based judgement, so curves no longer cause jitter.
- Braking now uses a latched hysteresis: once in the braking zone it no longer crosses the threshold back and forth, eliminating the brake→cruise→brake jitter.

## v0.3.5

### 中文
- 修复环线 / 绕行线路上的减速甚至停车问题。根因是路径进度按"空间距离最近的节点"计算：在环线上，路径会绕回自身附近，列车可能匹配到路径上很靠后但空间上很近的节点，导致剩余里程骤减（被误判为快到站而减速停车）、路径方向取错（被误判为逆行而满制动停车）。
- 路径进度改为**单调推进**：只允许沿路径前进，不会跳回；在进度附近的小窗口内搜索最近节点，避免整条路径的"空间最近"干扰。
- 航点下标改为按路径进度推进，路径后半段的道岔切换与转车台对齐动作现在能正常触发（此前依赖"速度环判定到达中间航点"，而按剩余里程制动时该判定不会触发）。
- 转车台对齐改为在列车接近并停稳时启动（进入 30 格范围且速度接近 0 时请求旋转到下一路径方向），不再依赖中间航点判定。
- 无法到达判定改用**路径剩余里程**（单调递减），直线距离判定在环线/绕行线路上会误报。

### English
- Fixed slowdowns and stops on loop / detour layouts. The root cause was that path progress was computed from the *spatially nearest* node: on a loop the path comes back near itself, so the train could match a node far along the path but spatially close, making the remaining distance collapse (mistaken for "nearly arrived" → decelerate to a stop) and yielding a wrong path direction (mistaken for wrong-way → full brake stop).
- Path progress is now **monotonic**: it only moves forward along the path, and the nearest node is searched in a small window around the current progress so a spatially-close node elsewhere on the path cannot interfere.
- The waypoint index now follows path progress, so switch changes and turntable alignment in the latter half of the route fire correctly (previously they depended on the speed governor reporting arrival at an intermediate waypoint, which no longer happens when braking by remaining distance).
- Turntable alignment is now requested when the train is close and stopped (within 30 blocks at near-zero speed), rotating it to the next path direction, instead of relying on intermediate-waypoint arrival.
- Unreachable detection now uses **path remaining distance** (monotonically decreasing); straight-line distance produced false positives on loop / detour layouts.

## v0.3.4

### 中文
- 修复 v0.3.2 / v0.3.3 未混淆版启动即崩溃的问题（`NoSuchFieldError: IRON`）。根因是构建流程缺陷而非代码问题：自动构建分两次调用，第二次会重新生成 jar，把已重映射（SRG 名）的产物覆盖回未重映射状态，导致产物里引用 `Material.IRON`，而运行时该字段实为 `Material.field_151573_f`。现已合并为单次构建，并新增产物自检，未重映射的产物会直接导致构建失败。

### English
- Fixed the unobfuscated build of v0.3.2 / v0.3.3 crashing on launch with `NoSuchFieldError: IRON`. The cause was a build pipeline defect rather than a code issue: the automated build invoked Gradle twice, and the second invocation regenerated the jar, overwriting the already-remapped (SRG-named) artifact with an un-remapped one — so the artifact referenced `Material.IRON` while at runtime that field is `Material.field_151573_f`. The build is now a single invocation, and a new artifact self-check fails the build if an un-remapped artifact is produced.

## v0.3.3

### 中文
- 修复 v0.3.2 混淆版无法启动的问题：混淆规则误将 Minecraft API 的 override 方法改名，导致父类默认实现被调用（表现为启动即崩溃「Cannot set property PropertyBool」）。现改为保留所有 public/protected 方法名，仅混淆类名、字段名与私有方法。
- 修复后已验证：`createBlockState` / `getMetaFromState` / `onBlockActivated` / `fromBytes` / `toBytes` / `onMessage` / `readFromNBT` 等覆盖方法在混淆产物中均保持原名。

### English
- Fixed the v0.3.2 obfuscated build failing to start: the obfuscation rules renamed Minecraft API override methods, so the base class default implementations were called instead (crash on launch with "Cannot set property PropertyBool"). Public and protected method names are now preserved; only class names, field names and private methods are obfuscated.
- Verified after the fix: `createBlockState` / `getMetaFromState` / `onBlockActivated` / `fromBytes` / `toBytes` / `onMessage` / `readFromNBT` and other overrides keep their original names in the obfuscated artifact.

## v0.3.2

### 中文
- 发布产物改用混淆版本：jar 内的类名、方法名与字段名已重命名，字符串文案以密文形式存储，调试信息（行号表）已剥离；反编译无法再直接还原出可读源码。
- 对外 jar 体积从约 278 KB 降至约 262 KB。

### English
- Releases now ship the obfuscated build: class, method and field names are renamed, string literals are stored encrypted, and debug info (line number tables) is stripped, so decompiling no longer yields readable source.
- The published jar shrank from ~278 KB to ~262 KB.

## v0.3.1

### 中文
- 新增 v0.3 纪念方块（「v0.3.0 纪念碑」）：基岩样式、不可破坏、无掉落，右击打开纪念页。

### English
- Added the v0.3 Memorial block ("v0.3.0 Memorial"): bedrock-styled, indestructible, drops nothing; right-click opens the memorial page.

## v0.3.0

### 中文
- **修复关键缺陷：空挡加油门、点击「前往站台」无反应**。根因：v0.2.9 引入的「弯道方向容差」逻辑把方向锁定改为「只有明显反向才切换」，但 `lockedDir` 初始值为 0，初始状态永远进不了该分支，导致方向值恒为 0 → 需要的换向器恒为 0 → 列车一直保持空挡，同时油门逻辑照常执行，表现为「空挡加油门」且列车不动。
- 修正方向初始化：路径模式下首次进入时立即按路径方向设定 `lockedDir`，后续仅在明显反向（dot < -0.3）时切换，兼顾弯道容差与正确初始化。
- 增加安全保险：换向器实际未到位（仍为空挡或与目标方向相反）时**一律不给油门**，杜绝「空挡加油门」再次出现。
- 移除 v0.2.9 引入的换向器调试日志（每 tick 刷屏）。

### English
- **Fixed a critical bug: throttle applied in neutral and "Go to Platform" doing nothing**. Root cause: the "curve direction tolerance" logic introduced in v0.2.9 changed direction locking to "only switch on clear reversal", but `lockedDir` starts at 0, so the initial state never entered that branch — the direction stayed 0, the required reverser stayed 0 (neutral), the train never left neutral while the throttle logic still ran, producing "throttle in neutral" with a stationary train.
- Direction initialization fixed: in path mode the first tick sets `lockedDir` from the path direction, and it only switches afterwards on clear reversal (dot < -0.3), keeping both curve tolerance and correct initialization.
- Added a safety guard: while the reverser is not actually in position (still neutral or opposite to the target direction) the throttle is **never applied**, preventing "throttle in neutral" from recurring.
- Removed the reverser debug logging added in v0.2.9 (it spammed every tick).

## v0.2.9

### 中文
- 修复弯道行驶振荡：旧版在弯道上每 tick 都按路径方向重新锁定 `lockedDir`，导致方向频繁切换（+1/-1），触发"逆行判断"→刹车→松刹→再加速的循环；改为**弯道容差**——只有路径方向与车头朝向明显反向（dot < -0.3，约 108° 以上）才切换方向，否则保持当前锁定，避免弯道误刹。
- 逆行判断同样加入容差：路径模式下只有 dot < -0.3 才视为逆行，允许 ~72° 的方向偏差（弯道正常转向范围）。

### English
- Fixed oscillation on curved track: the old version re-locked `lockedDir` every tick based on path direction, causing frequent direction flips (+1/-1) on curves, triggering "wrong-way detection" → brake → release → accelerate cycles; now uses **curve tolerance** — direction only switches when path direction is clearly opposite to heading (dot < -0.3, ~108° or more), otherwise keeps current lock to avoid false braking on curves.
- Wrong-way detection also uses tolerance: in path mode, only dot < -0.3 counts as wrong-way, allowing ~72° direction deviation (normal curve turning range).

## v0.2.8

### 中文
- 渐进式区块加载：寻路失败时加载**3 格宽走廊**（覆盖左右各 1 格，应对弯道可能偏离直线的情况），而非只加载中心直线；重试窗口从 5 秒（100 tick）扩大到 **12.5 秒（250 tick）**，给远距离或复杂地形更多加载时间。
- 失败提示优化：重试超限后不再只报"无法规划铁路路径"，改为明确提示玩家"请检查目标站台附近区块是否已加载，或手动加载后方区块后重试"，方便玩家排查。

### English
- Progressive chunk loading: when route planning fails, chunks along a **3-block-wide corridor** are force-loaded (covering ±1 block left/right to handle curved tracks that deviate from the straight line), instead of only the center line; retry window expanded from 5 seconds (100 ticks) to **12.5 seconds (250 ticks)**, giving more time for distant targets or complex terrain.
- Improved failure message: when retries are exhausted, the error now explicitly tells the player "please check whether chunks near the target platform are loaded, or manually load chunks ahead and retry", making it easier to troubleshoot.

## v0.2.7

### 中文
- 修复「附近没有已加载的 IR 轨道」反复出现的问题：寻路失败不再立即报错取消，改为**跨 tick 自动重试**（最多 5 秒），重试期间沿直线走廊强制加载区块并持续重建线路网；寻路成功后加载**整条路径**的区块（不再只加载前方两个航点），确保列车全程都有轨道数据。
- 重写制动逻辑：去掉「进入制动距离即满制动锁存直到停稳」，改为**按物理需求渐进制动**——所需减速度与最大减速度之比决定制动力，每 tick 平滑过渡；制动缓解也平滑进行，消除「突然全制动→停车→松刹→前蹭」的振荡循环。
- 强制停车区（距离 ≤1.8 格）仍保持满制动；热力保护与到达判定优先级不变。

### English
- Fixed the recurring "no loaded IR track nearby" error: route planning failures no longer abort immediately — they now **retry automatically across ticks** (up to 5 seconds), force-loading chunks along the straight-line corridor and rebuilding the rail network while waiting; after a successful plan, chunks along the **entire route** are force-loaded (not just the next two waypoints), so the train always has track data.
- Reworked braking: removed the "full-brake latch until stopped" behavior, replaced with **physics-based progressive braking** — brake force is proportional to the deceleration needed vs. maximum deceleration, smoothed each tick; brake release is also gradual, eliminating the "sudden full brake → stop → release → creep forward" oscillation.
- The hard-stop zone (distance ≤1.8 blocks) still applies full brake; thermal protection and arrival detection keep their priority.

## v0.2.5

### 中文
- 新增 GitHub Wiki 使用指南页（中英双语）：按实际操作顺序覆盖安装与依赖、方块与物品清单、建立车站与站台、调度台手动控制与单次任务、排班表编排与掉头操作项、道岔控制盒三种模式、信号机与道口控制盒、装卸载与能源补给、热力自动控制策略、线路网导航与自动通路、命令速查、配置项与常见问题。
- 更新日志页补齐 v0.2.0~v0.2.4 的中英双语条目，并同步「快速开始」页的新物品与操作流程。

### English
- Added a GitHub Wiki Usage Guide (bilingual): step-by-step coverage of installation and dependencies, blocks and items, creating stations and platforms, dispatch desk manual control and single tasks, schedule board routes with turnaround items, the three switch control box modes, signals and crossing boxes, cargo and fuel automation, thermal control strategy, rail-network navigation and automatic clearing, the command reference, configuration and troubleshooting.
- The changelog page now covers v0.2.0 through v0.2.4 in both languages, and the Getting Started page lists the new items and flows.

## v0.2.4

### 中文
- 新增线路网导航（先导航再通行）：把已加载的 IR 轨道构建成轨道拓扑图，任务启动与每次到站先在图上寻路再出发；无路径**提前报错**并取消任务，不再等列车开出去之后靠无进度判定误报。
- 修复“正常直线也会取消任务”的问题：旧的直线距离无进度判定不再作为主要依据，仅放宽为兜底（约 60 秒/128 格）。
- 道岔与转车台自动为列车通路：路径经过道岔时提前把对应道岔控制盒切换到直行/转弯（输出保留到下一次请求）；列车停上路径中的转车台后自动把转台旋转到**下一路径方向**再继续；路径需要在没有控制盒的道岔转弯时提前报错提示放置；玩家手动固定的道岔盒会作为寻路约束自动绕开。
- 运行中列车的区块自动加载/卸载：沿规划路径前方强制加载区块，通过后释放，参考机械动力火车的做法。
- 柴油油温自适应：120~142°C 区间按温度趋势**逐档**收油门（仍在上升→降低一档；不上升/开始下降→保持），降到 120°C 以下恢复速度环控制；≥142°C 才自动熄火冷却，105°C 自动重启；彻底消除油温与节流阀互相拉扯。

### English
- Added rail-network navigation (navigate first, then travel): loaded IR track is built into a track topology graph; tasks plan a route on the graph before departing and re-plan at every stop. No path → the task is cancelled **in advance** with an error instead of false "unreachable" reports mid-run.
- Fixed the issue where trains on perfectly straight track were cancelled: the old straight-line no-progress check is no longer the primary logic and is only kept as a relaxed fallback (~60 s / 128 blocks).
- Switches and turntables now clear the way automatically: when the route passes a switch, the linked Switch Control Box is pre-set to Straight/Turn (output kept until the next request); when a train stops on a turntable on its route, the table rotates to align with the **next path direction** before continuing; turning at a boxless switch reports an error in advance prompting placement; manually fixed boxes are respected as pathfinding constraints and routed around.
- Added automatic chunk load/unload for running trains: chunks ahead of the planned route are force-loaded and released once passed (similar to Create's trains).
- Adaptive diesel temperature control: within 120–142°C the throttle is stepped down **notch by notch** while the temperature keeps rising, held once it stops rising/falls, and normal control resumes below 120°C; the engine is only shut down at ≥142°C with auto-restart at 105°C — no more temperature/throttle fighting.

## v0.2.3

### 中文
- 新增道岔控制盒：紧贴 IR 道岔分支轨道方块放置，通过红石 15 走 IR 原生通道控制道岔（有红石=转弯，无红石=直行）；放置时会校验相邻 IR 轨道及其道岔归属，无效放置自动退回。
- 道岔控制盒三种模式：直行（无红石）/ 转弯（红石 15）/ 自动（由自动路线翻转红石，输出保留到下一次请求）；右击方块打开配置 GUI，控制需 OP 权限等级 2。
- 调度台岔路控制与地图选点改为选择道岔控制盒；选中后可用「直行」「转弯」「自动」按钮控制，并显示模式与红石输出状态；控制时自动清除 IR 道岔旧的强制状态（switchForced=NONE），保证红石通道生效。
- 自动路线岔路控制改为翻转道岔控制盒红石输出，不再直接写 IR 强制状态；接近分岔点 16 格内锁定已选方向，通过后红石保留到下一次请求。
- 新增便携式调度台物品：手持右键直接打开调度台界面（与放置式调度台同一 UI）。
- 修复油温与节流阀打架：热力保护只输出状态（停车/油门上限/滑行），由速度环作为油门与制动的唯一写入者统一执行；高温降功率阶段不再先加油再压回，140~142°C 只收油门滑行、不额外制动，142°C 自动熄火冷却、105°C 自动重启，全局热力保护同样覆盖。

### English
- Added the Switch Control Box: place it against an IR switch branch track block and it drives the turnout through IR's native redstone channel (powered = TURN, unpowered = STRAIGHT). Placement validates the adjacent IR rail and its switch membership; invalid placements are reverted automatically.
- Three modes for the box: Straight (no redstone) / Turn (redstone 15) / Auto (the automatic route flips the redstone; the output is kept until the next request). Right-click the block to open its config GUI; control requires OP level 2.
- Dispatch Desk switch control and map picking now target Switch Control Boxes instead of IR switch nodes, with Straight/Turn/Auto buttons and mode/redstone status shown; controlling clears the IR switch's old forced state (switchForced=NONE) so the redstone channel takes effect.
- Automatic route switch control now flips the box's redstone output instead of writing IR forced states directly; the chosen direction is locked within 16 blocks of the junction and the output is kept until the next request after passing.
- Added the Portable Dispatch Desk item: right-click while holding it to open the dispatch desk UI (same screen as the placed block).
- Fixed oil temperature fighting the throttle: thermal protection now only outputs state (hold / throttle cap / coast) and the speed governor is the single writer for throttle and brake; the derate stage no longer raises throttle only to clamp it back, 140~142°C cuts throttle and coasts without extra braking, ≥142°C shuts the engine down for cooling with auto-restart at 105°C, and global protection is covered as well.

## v0.2.2

### 中文
- 掉头重构为调度排班表中的独立操作项：可与停靠站一起添加、上移/下移/删除，例如“A站停靠 → 掉头 → B站停靠”；启动路线前会校验每个掉头项已选择位置。
- 指定位置掉头（主方案）：在排班表选中掉头项后打开地图选掉头点，地图自动高亮这一段起点（上一停靠停车点）与终点（下一停靠停车点）；列车到达后停稳并切换换向器（前进/后退取反），随后自动继续下一项。
- 转车台掉头（次级方案，效率较低）：掉头项可切换为“转车台”方式；地图渲染 IR 转车台并在转台中心显示白色选择方块；列车开上转车台停稳后自动请求转台旋转 180°（由 IR 转车台带车转向），旋转完成后继续下一项；超时或转车台丢失会报错停车并取消任务。
- 修复此前设置的掉头点在启动“前往站台”或启动排班表时被新任务重置导致仍提示“不掉头无法到达”的问题。
- 移除调度台旧的「地图选掉头点」按钮，掉头配置统一集中到排班表；无法到达检测与报错停车取消任务行为保留并更新提示。

### English
- Turnarounds are now independent items in the Schedule Board: add, reorder and delete them alongside stops, e.g. "Stop at A → Turnaround → Stop at B"; starting a route validates that every turnaround item has a chosen position.
- Turnaround Point (primary): select the turnaround item and pick the point on the map; the map automatically highlights this segment's start (previous stop point) and end (next stop point). The train stops, flips its reverser (forward/backward), and continues to the next item automatically.
- Turntable turnaround (secondary, slower): switch the item's mode to Turntable; the map renders IR turntables with a white selection square at the table center. The train stops on the turntable, the table is automatically rotated 180° (IR carries the train around), and the route continues after rotation; timeouts or a missing turntable report an error, stop the train and cancel the task.
- Fixed previously set turnaround points being reset when starting Go-to-Platform or starting a waybill (which caused "unreachable without turnaround" despite a set point).
- Removed the old Dispatch Desk "Pick Turnaround Point on Map" button; turnaround configuration now lives entirely in the Schedule Board. Unreachable detection and error/stop/cancel behavior are retained with updated messages.

## v0.2.1

### 中文
- 所有地图界面（调度台/排班表地图选点器、站台编辑器）统一俯视渲染 IR 列车真实模型；进入地图默认以玩家为中心，不再自动跳到最近目标。
- 停车算法改为按剩余距离与当前速度计算制动距离（v²/(2a)），进入制动距离后一次拉满制动并保持到停稳，消除刹车与油门来回交替；热力保护期间调度引擎不再与速度环争抢油门/制动。
- 新增无法到达检测：持续行驶约 30 秒且行驶超过 64 格仍无明显靠近目标时广播报错、停车并取消当前任务（释放站台/区间预约并停止对应运单）。
- 新增地图指定掉头点：调度台选中列车后点「地图选掉头点」在地图铁路位置选点，列车到点停稳并切换换向器后继续前往目标；掉头点附近没有铁路会被拒绝，无法到达掉头点或掉头后仍无法到达同样报错停车并提示重新选择。

### English
- All map screens (Dispatch Desk/Schedule Board map picker and Platform Editor) now render IR rolling stock models top-down; maps open centered on the player by default instead of jumping to the nearest target.
- Stopping now computes braking distance from current speed and remaining distance (v²/(2a)), applies full train brake once and holds it until stopped, eliminating throttle/brake alternation; thermal protection no longer fights the speed governor during holds.
- Added unreachable detection: moving for about 30 seconds and over 64 blocks without meaningful progress toward the target broadcasts an error, stops the train and cancels the current task (releasing platform/block reservations and stopping the waybill).
- Added map-selected turnaround point: select a train in the Dispatch Desk and use "Pick Turnaround Point on Map" to click a railway position; the train stops there, flips its reverser and resumes toward the target. Points with no nearby railway are rejected; failing to reach the point or still failing after reversing reports an error, stops the train and prompts for reselection.

## v0.2.0

### 中文
- 新增调度台岔路控制：通过地图选点选择 IR 轨道道岔节点，可手动「直行」「转弯」「自动」并显示强制状态与当前生效方向（修改需 OP 权限等级 2）。
- 新增自动路线岔路控制：自动调度/运单列车接近前方 48 格内的 IR 道岔时，按当前目标方向与道岔直行轴自动选择直行或转弯；通过后约 3 秒恢复为「自动」；玩家手动强制的岔路优先，不会被自动覆盖。
- 新增区间占用自动限速：前方 80 格内闭塞分区被其它列车占用或预约时，自动调度列车限速降至配置值（默认 25 km/h，0 为禁用）；新增命令 `/irdispatch section speedlimit [km/h]` 与配置 `section.occupancySpeedLimitKmh`。

### English
- Added Dispatch Desk switch control: pick an IR track switch node on the map and manually force Straight / Turn / Auto, with forced state and current effective direction shown (OP level 2 required to change).
- Added automatic route switch control: auto-dispatched/waybill trains approaching an IR switch within 48 blocks choose Straight or Turn based on the current target direction relative to the switch's straight axis; switches return to Auto about 3 seconds after passing; manually forced switches take priority and are not overridden.
- Added automatic section occupancy speed limit: when a block section ahead (within 80 blocks) is occupied or reserved by another train, the train's speed limit is reduced to a configured value (default 25 km/h, 0 disables); new command `/irdispatch section speedlimit [km/h]` and config `section.occupancySpeedLimitKmh`.

## v0.1.0

### 中文
- 首个正式版本。
- 调度台与调度排班表：列车状态查看、手动控制、路线编排（站台/车辆地图选择）、自适应滚动与翻页。
- 站台编辑器与可视化地图选点器：真实地形贴图与 IR 轨道渲染，范围左上角白色方块选择点，列车模型俯视渲染与中心选点。
- 区间闭塞与自动调度：纯手动信号机分区覆盖自动站台分区并预约互锁，慢车让快车（站内待避优先、区间前等候），站台占用自动同站换台。
- 信号机/道口控制盒：右击配置模式、半径与保持时间，红石 15 输出与 ATP 红灯停车。
- 物品/流体装卸载与柴油/蒸汽自动补给。
- 热力自动控制：蒸汽气压/炉温/水量分阶段管理，柴油油温降功率、必要时熄火冷却与自动重启暖机。
- 中英双语 README 与闭源声明。

### English
- First official release.
- Dispatch Desk and Schedule Board: train status, manual control, route planning with map-based platform/vehicle selection, responsive scrolling and paging.
- Platform Editor and Visual Map Picker: real terrain textures and IR track rendering, one-block white selection squares at range top-left, top-down train model rendering with center selection point.
- Block Sections and Auto Dispatch: manual signal regions override auto platform sections with reservation interlocking; slow trains yield to fast trains (station hold first, then before-section hold); automatic same-station platform reassignment when occupied.
- Signal / Crossing Boxes: right-click configuration of mode, radius and hold time; redstone 15 output and ATP stopping before red signals.
- Item/fluid loading/unloading and automatic diesel/steam refueling.
- Thermal Automation: phased steam pressure/temperature/water management; diesel derating, shutdown/cooling when necessary and automatic restart with warm-up.
- Bilingual README and closed-source license notice.
