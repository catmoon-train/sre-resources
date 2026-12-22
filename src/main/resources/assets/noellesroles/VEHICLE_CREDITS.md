# 载具音效来源 / Vehicle sound credits

仅列出本批新增的 `sounds/vehicle/*.ogg`。表中成品名同时是 `noellesroles:vehicle.` 后的事件名。所有外部单条音频均采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)，未将原始素材单独打包。

## 来源与许可

- 下表中的数字链接指向 Freesound 原作，后附上传者。`401555`、`369054`、`340670`、`401552`、`379383`、`394287` 使用 Freesound 公开提供的 HQ MP3。
- 其余数字编号使用 [FSD50K](https://doi.org/10.5281/zenodo.4060432) 中对应的 WAV。仅选用 `dev_clips_info_FSD50K.json` 或 `eval_clips_info_FSD50K.json` 中单条许可为 CC0 的音频。数据集的整理工作另按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 署名：Eduardo Fonseca、Xavier Favory、Jordi Pons、Frederic Font、Xavier Serra，Music Technology Group, Universitat Pompeu Fabra。下列混音对录音做了剪辑与改编，未分发数据集。
- `SF/`：[Sci-Fi Sounds](https://opengameart.org/content/sci-fi-sounds)，Kenney，CC0 1.0，包内 `Audio/`。
- `RPG/`：[50 RPG sound effects](https://opengameart.org/content/50-rpg-sound-effects)，Kenney Vleugels，CC0 1.0，包内 `OGG/`。

## 混音记录

所有成品均为 48 kHz 单声道 Ogg Vorbis，便于游戏按发声位置播放。循环分层选取稳定片段，按波形相关性对齐交叠区并交叉淡化，再叠加周期调制、滤波、动态处理和响度匹配。以下列出各成品的外部音源与额外处理。

| 循环成品 | 外部音源 / 作者 | 处理 |
|---|---|---|
| `patrol_engine.ogg` | [113216 · Porsche idle](https://freesound.org/s/113216/) · victormalloy；[401555 · SFX_Car_Engine_Outside_RPMMed](https://freesound.org/s/401555/) · GiocoSound | 跑车排气叠中转速低频，加入进气起伏与谐波。 |
| `jeep_engine.ogg` | [369054 · car_idle_ext_loop](https://freesound.org/s/369054/) · AndrewAlexander；[340670 · ATV_Engine_Idle](https://freesound.org/s/340670/) · mickyman5000 | 车外低频与越野车点火声分频，叠加不均匀的冲程和车架共振。 |
| `van_engine.ogg` | [332387 · idle_mitsubishi_lancer_exhaust_rear_side](https://freesound.org/s/332387/) · gladkiy；[401552 · SFX_Car_Engine_Outside_Idle](https://freesound.org/s/401552/) · GiocoSound；[340574 · Metallic_Rattle_Heavy_2](https://freesound.org/s/340574/) · mickyman5000 | 叠加后排气、怠速与钣金振动，短延迟模拟空车厢。 |
| `bus_engine.ogg` | [379379 · bus_engine_running_inside](https://freesound.org/s/379379/)、[379383 · bus_engine_running_outside](https://freesound.org/s/379383/) · 13FPanska_Sychra_Petr | 车内共鸣与车外机械声分频，加入低速风扇声。 |
| `tank_engine.ogg` | [328615 · Diesel engine 1](https://freesound.org/s/328615/) · Sandermotions；[149193 · tractor idling](https://freesound.org/s/149193/) · videog；[386172 · Chain pulley 750kg - Pulled up 1 short](https://freesound.org/s/386172/) · ldezem；`SF/impactMetal_003.ogg` | 柴油机与农机作底，链条、金属冲击切片后错位编排成履带节拍。 |
| `aether_engine.ogg` | `SF/engineCircular_001.ogg`、`SF/spaceEngineSmall_001.ogg` | 环形引擎与小型推进器叠加相位调制泛音、脉动气流。 |
| `bastion_engine.ogg` | [340686 · JCB_Hydraulic_Power_Steering](https://freesound.org/s/340686/) · mickyman5000；`SF/spaceEngine_001.ogg`、`SF/impactMetal_000.ogg` | 液压声与低速动力层叠加，金属碰撞切成执行器节拍。 |
| `gunship_engine.ogg` | [187681 · Helicopter Rotor Loop](https://freesound.org/s/187681/) · qubodup；[172667 · MILITARY ROTOR LOOP](https://freesound.org/s/172667/) · UnderlinedDesigns | 双旋翼录音叠加与叶片同步的风压脉冲、涡轮高音。 |
| `boat_engine.ogg` | [394287 · Speedboat Loop](https://freesound.org/s/394287/) · morganpurkis；[376796 · Gentle Waves - Quiet Beach 2](https://freesound.org/s/376796/) · amholma；[224011 · hilarie - sound of waves splashing against the boat as it moves through the water](https://freesound.org/s/224011/) · soundatADM | 快艇马达叠加船侧水花、起伏浪涌与螺旋桨脉冲。 |
| `motorcycle_engine.ogg` | [119455 · Motorbike Idling](https://freesound.org/s/119455/) · lmbubec；[274962 · 350cc bike firing](https://freesound.org/s/274962/) · rsn267 | 摩托怠速、350 cc 排气分层，加重间歇点火声。 |
| `bicycle_chain.ogg` | [185633 · bicycle-pedal](https://freesound.org/s/185633/) · gerfaut83；[274480 · bike-wheel-torque-looped](https://freesound.org/s/274480/) · yurkobb；[426731 · BIKE CHAIN - 1](https://freesound.org/s/426731/) · SamuelGremaud | 踏板、轮组、链条按踩踏节奏调制，削弱刺耳高频，加入轻微胎噪。 |

| 短音效成品 | 外部音源 / 作者 | 处理 |
|---|---|---|
| `bike_bell.ogg` | [383594 · bicycle-bell_03](https://freesound.org/s/383594/) · newagesoup；`RPG/metalClick.ogg` | 重排为两次敲击，加入弹片声、铃腔泛音和短反射。 |
| `boat_horn.ogg` | [346108 · Boat Horn](https://freesound.org/s/346108/) · limetoe；[99630 · foghorn](https://freesound.org/s/99630/) · tec studios | 船笛与低声部雾号错时叠加，加入簧片气流与远处反射。 |
| `launcher.ogg` | [162361 · Launching/Shooting Propelled Grenade](https://freesound.org/s/162361/) · qubodup；[237974 · Large Rocket Engine](https://freesound.org/s/237974/) · Zovex | 短发射爆音过渡至火箭尾流，加入下滑的喷气声与回声。 |
| `gunship_cannon.ogg` | [67507 · howitzer_gun_shot_2_no_echo](https://freesound.org/s/67507/) · qubodup；`SF/lowFrequency_explosion_001.ogg`、`SF/impactMetal_000.ogg` | 炮口瞬态、低频冲击与机件回位错时混合，保留短尾音。 |
