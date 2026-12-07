# 发条小镇 · 每个环境模型说明

这份说明逐项解释本次按六类整理的模型小包中的最终环境模型。每一条都给出名称、用途/造型、实际外包络尺寸与包内路径。尺寸为XYZ外包络（米），不自动等于通行净宽。全部GLB文件（含原始母体、装饰拆件与不同精度版本）另在[MODEL_FILES.csv](MODEL_FILES.csv)中逐文件列出。
## 先理解文件版本

- `.glb`：可导入引擎或Blender的模型；`.blend`：同目录或分包README指定的可编辑源文件。
- `_LOD0/_LOD1/_LOD2`：同一个设计的近/中/远景几何版本；`NV*_L0/L1`只有两级。不要把它们当成不同建筑。
- `_dry`：无雪替换版；普通有雪版与无雪版择一使用。
- `_festive`：含主体的圣诞组合；`_decor/_attachments`：独立装饰或货物，不要和组合版重复叠放。
- `incoming`：原始Tripo母体，未完成最后米制/接口校准；`design/references`：建模参考，不是最终交付模型。
- 场景单位为米。多数底部Z=0；水/冰表面Z=0；观景台原点在台面，支撑在负Z；曲段按弧心定位。最终以分包validation/manifest为准。
## 当前范围与限制

公开附件为可独立解压的普通小ZIP，每包保留完整模型文件夹，无需拼接。解压到同一目录可保持原有分类路径。

本轮F1–F4共55个环境模块，另收录已有雪件、街道、自然、公共设施、工坊外景、标志树与四个摊体。下表按用途/形状合并LOD与干湿季节文件，不把重复版本计算为新设计。五项商品/货车（MG01–04、WG01）只有参考图，**没有模型**。未接入主地图，控制器、碰撞、自动LOD、运行灯光和性能未验收。

## 积雪样板

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| S01 薄雪与静态足迹 | 薄雪表面带静态鞋印、轮槽研究，供路面叠放；不是动态踩雪系统。 | 7.030 × 4.985 × 0.060 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| S02 墙根堆雪 | 沿墙脚连续堆积的雪，用于建筑根部过渡。 | 6.360 × 0.800 × 0.271 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| S03 路侧堆雪 | 道路边缘的主次雪堆组合，保留中部通行空间。 | 6.736 × 1.355 × 0.234 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| S04 台阶覆雪 | 按踏步和平台分布的独立雪件，需要贴合目标台阶。 | 1.576 × 1.656 × 0.407 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| S05 长椅覆雪 | 座板与靠背顶部的分离雪条，需要匹配目标长椅。 | 1.734 × 0.608 × 0.530 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| S06 墙顶与柱帽覆雪 | 墙面压顶及柱头的小型覆雪组合，需要贴合支撑面。 | 7.008 × 0.476 × 0.216 | BLEND与GLB同目录；样板原点需按实际支撑面调整。 |
| Snow_Street_Study_v1 积雪街景综合样板 | 含石墙、长椅与台阶的雪面研究场景；其中设施是研究支架，不应替代最终设施资产。 | 7.200 × 5.600 × 2.032 | 参考场景，非单件生产模型。 |

文件定位：

- **S01** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S01/S01.glb`

- **S02** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S02/S02.glb`

- **S03** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S03/S03.glb`

- **S04** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S04/S04.glb`

- **S05** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S05/S05.glb`

- **S06** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/modules/S06/S06.glb`

- **Snow_Street_Study_v1** · `ClockworkTown_Environment_Assets_v1_P01.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Study_v1/Snow_Street_Study_v1.glb`

## 可复用雪件

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| SN01 薄雪斑 A | 不规则薄雪斑，可叠放在平坦支撑面上。 | 2.064 × 1.600 × 0.052 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN02 薄雪斑 B | 不规则薄雪斑，可叠放在平坦支撑面上。 | 1.524 × 1.900 × 0.061 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN03 狭长薄雪斑 | 不规则薄雪斑，可叠放在平坦支撑面上。 | 2.500 × 0.917 × 0.045 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN04 可拼接薄雪地块 A | 2米可拼接薄雪地块，用于成片覆盖路面。 | 2.000 × 2.000 × 0.044 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN05 可拼接薄雪地块 B | 2米可拼接薄雪地块，用于成片覆盖路面。 | 2.000 × 2.000 × 0.044 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN06 长墙根雪 | 沿墙脚的长条堆雪，墙面Y=0，雪向-Y展开。 | 2.300 × 0.609 × 0.246 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN07 短墙根雪 | 沿墙脚的长条堆雪，墙面Y=0，雪向-Y展开。 | 1.150 × 0.469 × 0.186 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN08 内转角墙根雪 | 用于墙根内转角的积雪过渡。 | 1.550 × 1.550 × 0.266 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN09 低矮独立雪堆 | 独立雪堆，用于路侧与空地层次。 | 1.101 × 0.865 × 0.218 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN10 狭长路边雪堆 | 独立雪堆，用于路侧与空地层次。 | 2.039 × 0.782 × 0.281 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN11 厚堆积雪 | 独立雪堆，用于路侧与空地层次。 | 1.623 × 1.287 × 0.436 | 三级LOD，纯静态雪；支撑面需贴合。 |
| SN12 窗台栏杆覆雪条 | 窗台、栏杆或窄压顶的薄雪条。 | 1.800 × 0.280 × 0.062 | 三级LOD，纯静态雪；支撑面需贴合。 |

文件定位：

- **SN01** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN01/SN01_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN01/SN01_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN01/SN01_LOD2.glb`

- **SN02** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN02/SN02_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN02/SN02_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN02/SN02_LOD2.glb`

- **SN03** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN03/SN03_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN03/SN03_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN03/SN03_LOD2.glb`

- **SN04** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN04/SN04_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN04/SN04_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN04/SN04_LOD2.glb`

- **SN05** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN05/SN05_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN05/SN05_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN05/SN05_LOD2.glb`

- **SN06** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN06/SN06_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN06/SN06_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN06/SN06_LOD2.glb`

- **SN07** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN07/SN07_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN07/SN07_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN07/SN07_LOD2.glb`

- **SN08** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN08/SN08_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN08/SN08_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN08/SN08_LOD2.glb`

- **SN09** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN09/SN09_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN09/SN09_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN09/SN09_LOD2.glb`

- **SN10** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN10/SN10_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN10/SN10_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN10/SN10_LOD2.glb`

- **SN11** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN11/SN11_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN11/SN11_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN11/SN11_LOD2.glb`

- **SN12** · `ClockworkTown_Environment_Assets_v1_P02.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN12/SN12_LOD0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN12/SN12_LOD1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Snow_Library_v2/assets/SN12/SN12_LOD2.glb`

## 街道设施

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| SF01 弧臂路灯 | 石座弧臂路灯；包含透射玻璃与低强度发光核心，运行点光源需另接。 | 0.810 × 0.560 × 3.335 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF02 弧背长椅 | 木座板、弧背与曲腿长椅，供街道、庭院休憩位置使用。 | 1.800 × 0.595 × 0.977 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF03 双向指路牌 | 双箭头木质指路牌，牌面留空可后续编辑文字或图标。 | 1.125 × 0.340 × 2.269 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF04 冬季花箱 | 木质冬季花箱，带常绿枝与浆果，用于门前和道路边缘。 | 1.200 × 0.600 × 0.827 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF05 围栏直段 | 可接续木围栏直段，用于地块与街道边界。 | 2.000 × 0.300 × 0.946 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF05_END 围栏端柱 | 围栏收尾端柱，与SF05直段配套使用。 | 0.300 × 0.300 × 0.946 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF05_CORNER 围栏转角 | 围栏转角件，用于边界改向。 | 1.100 × 1.100 × 0.946 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| SF06 带罩垃圾桶 | 带罩垃圾桶，用于街道服务设施。 | 0.544 × 0.544 × 0.896 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |

文件定位：

- **SF01** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF01/SF01.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF01/SF01_dry.glb`

- **SF02** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF02/SF02.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF02/SF02_dry.glb`

- **SF03** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF03/SF03.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF03/SF03_dry.glb`

- **SF04** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF04/SF04.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF04/SF04_dry.glb`

- **SF05** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05/SF05.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05/SF05_dry.glb`

- **SF05_END** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05_END/SF05_END.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05_END/SF05_END_dry.glb`

- **SF05_CORNER** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05_CORNER/SF05_CORNER.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF05_CORNER/SF05_CORNER_dry.glb`

- **SF06** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF06/SF06.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/assets/SF06/SF06_dry.glb`

## 独立圣诞挂件

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| CH01 松枝花环 | 可独立安装的松枝花环；适合门、柱、灯杆。 | 0.521 × 0.149 × 0.536 | 独立挂件；安装原点详见所在分包manifest.json。 |
| CH02 独立蝴蝶结 | 可独立安装的红色蝴蝶结，适合家具与栏杆。 | 0.363 × 0.086 × 0.224 | 独立挂件；安装原点详见所在分包manifest.json。 |
| CH03 松枝垂挂花绳 | 两端固定的松枝花绳，适合横梁、护栏与桥侧。 | 1.656 × 0.097 × 0.213 | 独立挂件；安装原点详见所在分包manifest.json。 |
| CH04 暖色星灯挂件 | 暖色星灯吊挂装饰；挂线顶部为安装原点。 | 0.281 × 0.047 × 0.350 | 独立挂件；安装原点详见所在分包manifest.json。 |
| CH05 暖色灯串 | 暖色灯串，左右端点约X=±0.8米；发光材质不等于运行灯光。 | 1.601 × 0.024 × 0.148 | 独立挂件；安装原点详见所在分包manifest.json。 |

文件定位：

- **CH01** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/festive/assets/CH01/CH01.glb`

- **CH02** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/festive/assets/CH02/CH02.glb`

- **CH03** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/festive/assets/CH03/CH03.glb`

- **CH04** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/festive/assets/CH04/CH04.glb`

- **CH05** · `ClockworkTown_Environment_Assets_v1_P03.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Street_Furniture_Christmas_v1/festive/assets/CH05/CH05.glb`

## 植被与岩石

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| NV01 宽冠雪松 | 圆润分层树冠的常绿雪松，用于街道绿化与山坡植被。 | 2.360 × 2.360 × 5.728 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV02 高窄雪松 | 圆润分层树冠的常绿雪松，用于街道绿化与山坡植被。 | 2.140 × 2.140 × 6.734 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV03 矮壮雪松 | 圆润分层树冠的常绿雪松，用于街道绿化与山坡植被。 | 2.379 × 2.379 × 4.422 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV04 冬青灌木 | 低矮冬季常绿灌木，用于花园、庭院和墙边。 | 0.962 × 0.870 × 0.840 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV05 低矮常绿灌木 | 低矮冬季常绿灌木，用于花园、庭院和墙边。 | 1.044 × 1.136 × 0.559 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV06 冬季枯枝丛 | 冬季枯枝丛，用于空地与坡脚植被层次。 | 0.630 × 0.634 × 0.916 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV07 低矮岩石组 | 成组风化岩石，用于路边与坡地过渡。 | 2.024 × 0.880 × 0.553 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV08 孤立风化岩 | 独立风化岩，用于点景与山坡。 | 1.174 × 0.863 × 1.156 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |
| NV09 狭长岩石组 | 成组风化岩石，用于路边与坡地过渡。 | 2.463 × 1.117 × 0.563 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 _L0为近景，_L1为较低面数远景；自动切换未实现。 |

文件定位：

- **NV01** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV01_L0/NV01_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV01_L0/NV01_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV01_L1/NV01_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV01_L1/NV01_L1_dry.glb`

- **NV02** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV02_L0/NV02_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV02_L0/NV02_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV02_L1/NV02_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV02_L1/NV02_L1_dry.glb`

- **NV03** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV03_L0/NV03_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV03_L0/NV03_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV03_L1/NV03_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV03_L1/NV03_L1_dry.glb`

- **NV04** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV04_L0/NV04_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV04_L0/NV04_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV04_L1/NV04_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV04_L1/NV04_L1_dry.glb`

- **NV05** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV05_L0/NV05_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV05_L0/NV05_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV05_L1/NV05_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV05_L1/NV05_L1_dry.glb`

- **NV06** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV06_L0/NV06_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV06_L0/NV06_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV06_L1/NV06_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV06_L1/NV06_L1_dry.glb`

- **NV07** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV07_L0/NV07_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV07_L0/NV07_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV07_L1/NV07_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV07_L1/NV07_L1_dry.glb`

- **NV08** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV08_L0/NV08_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV08_L0/NV08_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV08_L1/NV08_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV08_L1/NV08_L1_dry.glb`

- **NV09** · `ClockworkTown_Environment_Assets_v1_P04.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV09_L0/NV09_L0.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV09_L0/NV09_L0_dry.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV09_L1/NV09_L1.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Nature_Assets_v1/assets/NV09_L1/NV09_L1_dry.glb`

## 公共设施

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| PC01 冬季石雕喷泉 | 冬季停水的石雕喷泉，盆内为静态薄冰，没有流水模拟。 | 3.720 × 3.720 × 2.351 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| PC02 铜接件弧梁廊架 | 木弧梁与铜接件构成的开放式廊架，供步道遮廊或庭院景观。 | 4.880 × 2.860 × 3.095 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| PC03 双向休憩小庭院 | 组合庭院：两侧长椅、花箱与铺地，保持双向开口。 | 4.988 × 3.988 × 1.025 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| PC04 石栏台地花园 | 较大的石栏台地花园，组合长椅、花箱与铺地；挡土和地形需另接。 | 7.988 × 4.988 × 1.034 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| PC05 铜脊星冠旋转木马 | 铜脊屋顶、星冠与玩具坐骑组成的旋转木马；当前为静态模型。 | 7.620 × 7.620 × 6.250 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |

文件定位：

- **PC01** · `ClockworkTown_Environment_Assets_v1_P05.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC01/PC01.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC01/PC01_dry.glb`

- **PC02** · `ClockworkTown_Environment_Assets_v1_P05.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC02/PC02.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC02/PC02_dry.glb`

- **PC03** · `ClockworkTown_Environment_Assets_v1_P05.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC03/PC03.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC03/PC03_dry.glb`

- **PC04** · `ClockworkTown_Environment_Assets_v1_P05.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC04/PC04.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC04/PC04_dry.glb`

- **PC05** · `ClockworkTown_Environment_Assets_v1_P05.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC05/PC05.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Public_Facilities_v1/assets/PC05/PC05_dry.glb`

## 工坊室外道具

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| YD01 室外礼盒组合 | 室外礼盒与丝带组合，可用作树下装饰或货物；不是新增摊位商品。 | 1.150 × 0.541 × 0.496 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| YD02 独立木料堆 | 带地面支撑的独立木材堆，用于木工坊、仓库外部。 | 2.614 × 1.150 × 0.904 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| YD03 工坊零件架 | 工坊零件架，放置齿轮与材料箱，供维修或工坊外景使用。 | 1.940 × 1.320 × 2.168 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |
| YD04 工坊四轮手推车 | 木质四轮手推车，轮轴为独立对象；当前无驾驶与物理控制。 | 1.904 × 0.925 × 0.934 | 雪版与_dry无雪版为同一个设计的替换版本，不应重叠摆放。 |

文件定位：

- **YD01** · `ClockworkTown_Environment_Assets_v1_P06.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD01/YD01.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD01/YD01_dry.glb`

- **YD02** · `ClockworkTown_Environment_Assets_v1_P06.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD02/YD02.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD02/YD02_dry.glb`

- **YD03** · `ClockworkTown_Environment_Assets_v1_P06.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD03/YD03.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD03/YD03_dry.glb`

- **YD04** · `ClockworkTown_Environment_Assets_v1_P06.zip`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD04/YD04.glb`
  - `ClockworkTown_Environment_Assets_v1/ClockworkTown_Yard_Props_v1/assets/YD04/YD04_dry.glb`

## 标志树与摊位

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| CT01 发条许愿树 | 9米高发条许愿树，带八音盒式底座、玩具火车环与星冠；6个清楚齿轮独立，其余主体为Tripo网格。 | 3.612 × 3.079 × 9.000 | Tripo主体PBR，Blender米制校准；无经营或交互脚本。 |
| ST01 玩具摊 | 玩具摊位空摊体，柜台与货架预留商品摆放；商品MG01未建。 | 2.980 × 3.002 × 3.153 | Tripo主体PBR，Blender米制校准；无经营或交互脚本。 |
| ST02 烘焙摊 | 烘焙摊位空摊体，柜台材质已局部修复；烘焙商品MG02未建。 | 2.973 × 3.078 × 3.400 | Tripo主体PBR，Blender米制校准；无经营或交互脚本。 |
| ST03 饰品摊 | 圣诞饰品空摊体；陈列饰品MG03未建。 | 2.947 × 3.179 × 3.400 | Tripo主体PBR，Blender米制校准；无经营或交互脚本。 |
| ST04 饮品摊 | 热饮空摊体，保留原模型局部小突起；热饮套件MG04未建。 | 2.980 × 3.085 × 3.366 | Tripo主体PBR，Blender米制校准；无经营或交互脚本。 |

文件定位：

- **CT01** · `ClockworkTown_Tripo_Landmark_Market_v2_P01.zip`
  - `ClockworkTown_Tripo_Landmark_Market_v2/landmark_tree_redesign_v2/final/CT01_Clockwork_Wishing_Tree.glb`

- **ST01** · `ClockworkTown_Tripo_Landmark_Market_v2_P02.zip`
  - `ClockworkTown_Tripo_Landmark_Market_v2/standalone_stalls_tripo_v1/final/ST01/ST01.glb`

- **ST02** · `ClockworkTown_Tripo_Landmark_Market_v2_P02.zip`
  - `ClockworkTown_Tripo_Landmark_Market_v2/standalone_stalls_tripo_v1/final/ST02/ST02.glb`

- **ST03** · `ClockworkTown_Tripo_Landmark_Market_v2_P02.zip`
  - `ClockworkTown_Tripo_Landmark_Market_v2/standalone_stalls_tripo_v1/final/ST03/ST03.glb`

- **ST04** · `ClockworkTown_Tripo_Landmark_Market_v2_P02.zip`
  - `ClockworkTown_Tripo_Landmark_Market_v2/standalone_stalls_tripo_v1/final/ST04/ST04.glb`

## 桥梁与地标

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| BR01 石拱铁路桥 | 厚石拱铁路桥，轨道连接跨度18米、轨距1.56米；实际外宽5.51米，明显大于早期3.5米引导带，地图接入须核对。 | 19.400 × 5.512 × 5.550 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |
| BR02 南侧木桥 | 南侧木桥，厚柱与扶手，通行净宽2.5米；实际外宽约3.66米，桥面Z=0.8米。 | 8.000 × 3.663 × 1.950 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |
| BR03 北侧木桥 | 北侧木桥，复用南桥母体并调整装饰；与南桥相同通行净宽。 | 8.000 × 3.663 × 1.950 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |
| IA01 冰拱 | 可穿行的冰拱，内侧切面已补贴图；至少3.2米宽、3.3米高的静态净空采样通过。 | 5.800 × 6.000 × 4.700 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |
| LP01 南观景台 | 南观景台，木平台、护栏和下部支撑；原点在桥面，支撑伸至负Z。 | 6.000 × 8.000 × 2.450 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |
| LP02 北观景台 | 北观景台，与南台共用母体并区分装饰，入口保持南北贯通。 | 6.000 × 8.000 × 2.450 | 普通版、_festive圣诞组合与_decor装饰件有重复内容，按需择一；静态检查不等于控制器测试。 |

文件定位：

- **BR01** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P01.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR01/BR01.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR01/BR01_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR01/BR01_festive.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR01/BR01_structure.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR01/BR01_tracks.glb`

- **BR02** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P02.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR02/BR02.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR02/BR02_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR02/BR02_festive.glb`

- **BR03** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P02.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR03/BR03.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR03/BR03_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/BR03/BR03_festive.glb`

- **IA01** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P03.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/IA01/IA01.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/IA01/IA01_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/IA01/IA01_festive.glb`

- **LP01** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P03.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP01/LP01.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP01/LP01_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP01/LP01_festive.glb`

- **LP02** · `ClockworkTown_Crossings_Landmarks_Tripo_v1_P04.zip`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP02/LP02.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP02/LP02_decor.glb`
  - `ClockworkTown_Crossings_Landmarks_Tripo_v1/final/LP02/LP02_festive.glb`

## 道路、台阶与挡墙

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| CB_Curve_R1 圆角路缘 半径1米 | 石路缘模块，用于铺装边缘；直段、端头及不同半径转角按名称区分。 | 1.130 × 1.134 × 0.240 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| CB_Curve_R2 圆角路缘 半径2米 | 石路缘模块，用于铺装边缘；直段、端头及不同半径转角按名称区分。 | 2.130 × 2.130 × 0.240 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| CB_End 路缘端头1米 | 石路缘模块，用于铺装边缘；直段、端头及不同半径转角按名称区分。 | 1.000 × 0.280 × 0.240 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| CB_Straight_2m 直线路缘2米 | 石路缘模块，用于铺装边缘；直段、端头及不同半径转角按名称区分。 | 2.000 × 0.280 × 0.240 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Cross 十字路口 | 四向交叉路口石铺地面。 | 6.000 × 6.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Curve_45_2 45度弯路 2米 | 石铺路弯道，名称中的45/90为转角，末尾2/2p5为通行宽度。 | 2.586 × 2.828 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Curve_45_2p5 45度弯路 2.5米 | 石铺路弯道，名称中的45/90为转角，末尾2/2p5为通行宽度。 | 3.013 × 3.005 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Curve_90_2 90度弯路 2米 | 石铺路弯道，名称中的45/90为转角，末尾2/2p5为通行宽度。 | 4.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Curve_90_2p5 90度弯路 2.5米 | 石铺路弯道，名称中的45/90为转角，末尾2/2p5为通行宽度。 | 4.250 × 4.250 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Ramp_0p5 缓坡 高差0.5米 | 4米长石铺坡道，名称末尾为抬升高度（米）。 | 2.500 × 4.000 × 0.622 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Ramp_1 缓坡 高差1米 | 4米长石铺坡道，名称末尾为抬升高度（米）。 | 2.500 × 4.000 × 1.120 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Straight_1p5 1.5米宽直路 | 石铺路直段，用于按指定净宽接续街道；表面有细微起伏，雪和圣诞装饰另加。 | 1.500 × 4.000 × 0.141 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Straight_2 2米宽直路 | 石铺路直段，用于按指定净宽接续街道；表面有细微起伏，雪和圣诞装饰另加。 | 2.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Straight_2p5 2.5米宽直路 | 石铺路直段，用于按指定净宽接续街道；表面有细微起伏，雪和圣诞装饰另加。 | 2.500 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Straight_4 4米宽直路 | 石铺路直段，用于按指定净宽接续街道；表面有细微起伏，雪和圣诞装饰另加。 | 4.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Straight_6 6米宽直路 | 石铺路直段，用于按指定净宽接续街道；表面有细微起伏，雪和圣诞装饰另加。 | 6.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Tee 丁字路口 | 三向丁字路口石铺地面。 | 6.000 × 4.312 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Transition_4_2p5 路宽过渡 4到2.5米 | 不同路宽之间的收放过渡段，名称中的数字为两端通行宽度。 | 4.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RD_Transition_6_4 路宽过渡 6到4米 | 不同路宽之间的收放过渡段，名称中的数字为两端通行宽度。 | 6.000 × 4.000 × 0.144 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Corner_In 挡墙内转角 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 6.000 × 2.550 × 2.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Curve_90 四分之一圆挡墙 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 3.255 × 3.263 × 2.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Straight_2x2 短挡墙2×2米 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 2.000 × 0.550 × 2.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Straight_4x1 挡墙4×1米 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 4.000 × 0.550 × 1.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Straight_4x2 挡墙4×2米 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 4.000 × 0.550 × 2.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| RW_Tall_4x4 高挡墙4×4米 | 厚石挡墙模块，用于台地边界；尺寸、弧线与内转角按名称区分。 | 4.000 × 0.550 × 4.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| ST_Flight_3 3级石阶 | 石质台阶模块，用于步行高差连接。 | 2.400 × 0.900 × 0.522 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| ST_Flight_6 6级石阶 | 石质台阶模块，用于步行高差连接。 | 2.400 × 1.800 × 1.043 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| ST_North_23 北高街23级石阶 | 石质台阶模块，用于步行高差连接。 23级，总升高4米、水平长度6.9米，每级高4/23米、踏步深0.3米。 | 2.100 × 6.900 × 4.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| ST_South_23 南高街23级石阶 | 石质台阶模块，用于步行高差连接。 23级，总升高4米、水平长度6.9米，每级高4/23米、踏步深0.3米。 | 2.400 × 6.900 × 4.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |
| ST_Unit 单级石阶 | 石质台阶模块，用于步行高差连接。 | 2.400 × 0.300 × 0.174 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 |

文件定位：

- **CB_Curve_R1** · `ClockworkTown_Circulation_Kit_Tripo_v1_P01.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R1/CB_Curve_R1_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R1/CB_Curve_R1_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R1/CB_Curve_R1_LOD2.glb`

- **CB_Curve_R2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P01.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R2/CB_Curve_R2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R2/CB_Curve_R2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Curve_R2/CB_Curve_R2_LOD2.glb`

- **CB_End** · `ClockworkTown_Circulation_Kit_Tripo_v1_P01.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_End/CB_End_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_End/CB_End_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_End/CB_End_LOD2.glb`

- **CB_Straight_2m** · `ClockworkTown_Circulation_Kit_Tripo_v1_P02.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Straight_2m/CB_Straight_2m_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Straight_2m/CB_Straight_2m_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/CB_Straight_2m/CB_Straight_2m_LOD2.glb`

- **RD_Cross** · `ClockworkTown_Circulation_Kit_Tripo_v1_P02.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Cross/RD_Cross_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Cross/RD_Cross_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Cross/RD_Cross_LOD2.glb`

- **RD_Curve_45_2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P02.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2/RD_Curve_45_2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2/RD_Curve_45_2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2/RD_Curve_45_2_LOD2.glb`

- **RD_Curve_45_2p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P03.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2p5/RD_Curve_45_2p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2p5/RD_Curve_45_2p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_45_2p5/RD_Curve_45_2p5_LOD2.glb`

- **RD_Curve_90_2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P03.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2/RD_Curve_90_2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2/RD_Curve_90_2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2/RD_Curve_90_2_LOD2.glb`

- **RD_Curve_90_2p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P03.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2p5/RD_Curve_90_2p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2p5/RD_Curve_90_2p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Curve_90_2p5/RD_Curve_90_2p5_LOD2.glb`

- **RD_Ramp_0p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P04.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_0p5/RD_Ramp_0p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_0p5/RD_Ramp_0p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_0p5/RD_Ramp_0p5_LOD2.glb`

- **RD_Ramp_1** · `ClockworkTown_Circulation_Kit_Tripo_v1_P04.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_1/RD_Ramp_1_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_1/RD_Ramp_1_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Ramp_1/RD_Ramp_1_LOD2.glb`

- **RD_Straight_1p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P04.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_1p5/RD_Straight_1p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_1p5/RD_Straight_1p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_1p5/RD_Straight_1p5_LOD2.glb`

- **RD_Straight_2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P05.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2/RD_Straight_2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2/RD_Straight_2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2/RD_Straight_2_LOD2.glb`

- **RD_Straight_2p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P05.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2p5/RD_Straight_2p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2p5/RD_Straight_2p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_2p5/RD_Straight_2p5_LOD2.glb`

- **RD_Straight_4** · `ClockworkTown_Circulation_Kit_Tripo_v1_P05.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_4/RD_Straight_4_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_4/RD_Straight_4_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_4/RD_Straight_4_LOD2.glb`

- **RD_Straight_6** · `ClockworkTown_Circulation_Kit_Tripo_v1_P06.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_6/RD_Straight_6_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_6/RD_Straight_6_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Straight_6/RD_Straight_6_LOD2.glb`

- **RD_Tee** · `ClockworkTown_Circulation_Kit_Tripo_v1_P06.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Tee/RD_Tee_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Tee/RD_Tee_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Tee/RD_Tee_LOD2.glb`

- **RD_Transition_4_2p5** · `ClockworkTown_Circulation_Kit_Tripo_v1_P06.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_4_2p5/RD_Transition_4_2p5_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_4_2p5/RD_Transition_4_2p5_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_4_2p5/RD_Transition_4_2p5_LOD2.glb`

- **RD_Transition_6_4** · `ClockworkTown_Circulation_Kit_Tripo_v1_P07.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_6_4/RD_Transition_6_4_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_6_4/RD_Transition_6_4_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RD_Transition_6_4/RD_Transition_6_4_LOD2.glb`

- **RW_Corner_In** · `ClockworkTown_Circulation_Kit_Tripo_v1_P07.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Corner_In/RW_Corner_In_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Corner_In/RW_Corner_In_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Corner_In/RW_Corner_In_LOD2.glb`

- **RW_Curve_90** · `ClockworkTown_Circulation_Kit_Tripo_v1_P07.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Curve_90/RW_Curve_90_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Curve_90/RW_Curve_90_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Curve_90/RW_Curve_90_LOD2.glb`

- **RW_Straight_2x2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P07.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_2x2/RW_Straight_2x2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_2x2/RW_Straight_2x2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_2x2/RW_Straight_2x2_LOD2.glb`

- **RW_Straight_4x1** · `ClockworkTown_Circulation_Kit_Tripo_v1_P08.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x1/RW_Straight_4x1_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x1/RW_Straight_4x1_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x1/RW_Straight_4x1_LOD2.glb`

- **RW_Straight_4x2** · `ClockworkTown_Circulation_Kit_Tripo_v1_P08.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x2/RW_Straight_4x2_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x2/RW_Straight_4x2_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Straight_4x2/RW_Straight_4x2_LOD2.glb`

- **RW_Tall_4x4** · `ClockworkTown_Circulation_Kit_Tripo_v1_P08.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Tall_4x4/RW_Tall_4x4_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Tall_4x4/RW_Tall_4x4_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/RW_Tall_4x4/RW_Tall_4x4_LOD2.glb`

- **ST_Flight_3** · `ClockworkTown_Circulation_Kit_Tripo_v1_P08.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_3/ST_Flight_3_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_3/ST_Flight_3_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_3/ST_Flight_3_LOD2.glb`

- **ST_Flight_6** · `ClockworkTown_Circulation_Kit_Tripo_v1_P09.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_6/ST_Flight_6_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_6/ST_Flight_6_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Flight_6/ST_Flight_6_LOD2.glb`

- **ST_North_23** · `ClockworkTown_Circulation_Kit_Tripo_v1_P09.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_North_23/ST_North_23_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_North_23/ST_North_23_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_North_23/ST_North_23_LOD2.glb`

- **ST_South_23** · `ClockworkTown_Circulation_Kit_Tripo_v1_P09.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_South_23/ST_South_23_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_South_23/ST_South_23_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_South_23/ST_South_23_LOD2.glb`

- **ST_Unit** · `ClockworkTown_Circulation_Kit_Tripo_v1_P10.zip`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Unit/ST_Unit_LOD0.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Unit/ST_Unit_LOD1.glb`
  - `ClockworkTown_Circulation_Kit_Tripo_v1/final/ST_Unit/ST_Unit_LOD2.glb`

## 溪谷与运输

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| BK_Curve45 45度弯曲溪岸 | 覆雪溪岸石体，用于溪流两侧地形过渡；直、短与45度弯段分别拼接。 | 1.840 × 3.936 × 0.800 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| BK_Short 短溪岸过渡 | 覆雪溪岸石体，用于溪流两侧地形过渡；直、短与45度弯段分别拼接。 | 2.000 × 2.000 × 0.800 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| BK_Straight 覆雪直溪岸 | 覆雪溪岸石体，用于溪流两侧地形过渡；直、短与45度弯段分别拼接。 | 4.000 × 2.000 × 0.800 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| GR_Festive 圣诞护栏组合 | 山谷木护栏及其横档、独立柱件；Festive版附可单独移除的松枝花绳。 | 2.001 × 0.455 × 1.150 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| GR_Post 独立护栏柱 | 山谷木护栏及其横档、独立柱件；Festive版附可单独移除的松枝花绳。 | 0.400 × 0.351 × 1.145 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| GR_Section 山谷护栏整段 | 山谷木护栏及其横档、独立柱件；Festive版附可单独移除的松枝花绳。 | 2.001 × 0.362 × 1.150 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| GR_Span 独立护栏横档 | 山谷木护栏及其横档、独立柱件；Festive版附可单独移除的松枝花绳。 | 1.200 × 0.280 × 0.726 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| IC_Creek 3.6米溪流冰面 | 青蓝色带裂纹静态冰片；局部Z=0为表面，厚度位于负Z；无破冰玩法。 | 3.602 × 3.997 × 0.107 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| IC_Curve15 15度弯溪冰面 | 青蓝色带裂纹静态冰片；局部Z=0为表面，厚度位于负Z；无破冰玩法。 | 4.042 × 4.403 × 0.107 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| IC_Sheet 冰面方片 | 青蓝色带裂纹静态冰片；局部Z=0为表面，厚度位于负Z；无破冰玩法。 | 4.002 × 3.997 × 0.107 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| RB_Bed 天然卵石溪床 | 卵石溪床底片，用于水面或冰面下；溪流版宽约3.6米。 | 4.000 × 4.000 × 0.121 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| RB_Creek 窄溪床过渡 | 卵石溪床底片，用于水面或冰面下；溪流版宽约3.6米。 | 3.600 × 4.000 × 0.121 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| SL_Empty 空载货运雪橇 | 木质货运雪橇；Empty为空载，Gifts附独立礼物货载，未接驾驶或物理。 | 2.000 × 0.900 × 0.650 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| SL_Gifts 独立礼物货载雪橇 | 木质货运雪橇；Empty为空载，Gifts附独立礼物货载，未接驾驶或物理。 | 2.000 × 0.900 × 0.721 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| WT_Creek 3.6米静态溪流水面 | 静态透射水面，Transmission=0.78，IOR=1.333；表面Z=0，无流动动画。 | 3.600 × 3.999 × 0.040 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| WT_Sheet 静态透射水面 | 静态透射水面，Transmission=0.78，IOR=1.333；表面Z=0，无流动动画。 | 4.000 × 4.000 × 0.041 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |

文件定位：

- **BK_Curve45** · `ClockworkTown_Creek_Valley_Tripo_v1_P01.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Curve45/BK_Curve45_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Curve45/BK_Curve45_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Curve45/BK_Curve45_LOD2.glb`

- **BK_Short** · `ClockworkTown_Creek_Valley_Tripo_v1_P01.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Short/BK_Short_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Short/BK_Short_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Short/BK_Short_LOD2.glb`

- **BK_Straight** · `ClockworkTown_Creek_Valley_Tripo_v1_P01.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Straight/BK_Straight_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Straight/BK_Straight_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/BK_Straight/BK_Straight_LOD2.glb`

- **GR_Festive** · `ClockworkTown_Creek_Valley_Tripo_v1_P01.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Festive/GR_Festive_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Festive/GR_Festive_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Festive/GR_Festive_LOD2.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Festive/GR_Festive_attachments.glb`

- **GR_Post** · `ClockworkTown_Creek_Valley_Tripo_v1_P01.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Post/GR_Post_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Post/GR_Post_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Post/GR_Post_LOD2.glb`

- **GR_Section** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Section/GR_Section_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Section/GR_Section_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Section/GR_Section_LOD2.glb`

- **GR_Span** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Span/GR_Span_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Span/GR_Span_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/GR_Span/GR_Span_LOD2.glb`

- **IC_Creek** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Creek/IC_Creek_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Creek/IC_Creek_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Creek/IC_Creek_LOD2.glb`

- **IC_Curve15** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Curve15/IC_Curve15_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Curve15/IC_Curve15_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Curve15/IC_Curve15_LOD2.glb`

- **IC_Sheet** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Sheet/IC_Sheet_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Sheet/IC_Sheet_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/IC_Sheet/IC_Sheet_LOD2.glb`

- **RB_Bed** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Bed/RB_Bed_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Bed/RB_Bed_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Bed/RB_Bed_LOD2.glb`

- **RB_Creek** · `ClockworkTown_Creek_Valley_Tripo_v1_P02.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Creek/RB_Creek_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Creek/RB_Creek_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/RB_Creek/RB_Creek_LOD2.glb`

- **SL_Empty** · `ClockworkTown_Creek_Valley_Tripo_v1_P03.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Empty/SL_Empty_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Empty/SL_Empty_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Empty/SL_Empty_LOD2.glb`

- **SL_Gifts** · `ClockworkTown_Creek_Valley_Tripo_v1_P03.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Gifts/SL_Gifts_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Gifts/SL_Gifts_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Gifts/SL_Gifts_LOD2.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/SL_Gifts/SL_Gifts_attachments.glb`

- **WT_Creek** · `ClockworkTown_Creek_Valley_Tripo_v1_P03.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Creek/WT_Creek_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Creek/WT_Creek_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Creek/WT_Creek_LOD2.glb`

- **WT_Sheet** · `ClockworkTown_Creek_Valley_Tripo_v1_P03.zip`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Sheet/WT_Sheet_LOD0.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Sheet/WT_Sheet_LOD1.glb`
  - `ClockworkTown_Creek_Valley_Tripo_v1/final/WT_Sheet/WT_Sheet_LOD2.glb`

## 远景地景

| ID与名称 | 是什么、怎么用 | 实际XYZ尺寸（米） | 版本注意 |
| --- | --- | --- | --- |
| MT01 远景雪峰群 | 高耸雪峰群，供地图外围远景背景使用，不是已验证可行走地形。 | 80.011 × 44.986 × 55.022 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| MT02 远景连绵山脊 | 横向展开的连绵山脊，供较低天际线与远景围合使用。 | 89.994 × 29.971 × 35.000 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |
| RF01 外围弧形岩壁地景 | 由MT02山脊母体压低、收窄并弯曲得到的外围岩壁变体，保留原UV/PBR；没有新的RF01云端生成模型。 | 39.989 × 10.633 × 19.999 | 三级LOD，LOD0近景、LOD1中景、LOD2远景；运行自动切换未实现。 原生主体覆雪不可语义分离。 |

文件定位：

- **MT01** · `ClockworkTown_Distant_Scenery_Tripo_v1.zip`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT01/MT01_LOD0.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT01/MT01_LOD1.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT01/MT01_LOD2.glb`

- **MT02** · `ClockworkTown_Distant_Scenery_Tripo_v1.zip`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT02/MT02_LOD0.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT02/MT02_LOD1.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/MT02/MT02_LOD2.glb`

- **RF01** · `ClockworkTown_Distant_Scenery_Tripo_v1.zip`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/RF01/RF01_LOD0.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/RF01/RF01_LOD1.glb`
  - `ClockworkTown_Distant_Scenery_Tripo_v1/final/RF01/RF01_LOD2.glb`

## 待建，不要当作成品

| ID | 目标 | 状态 |
| --- | --- | --- |
| MG01 | 玩具陈列托盘 | 参考图完成，未建模 |
| MG02 | 烘焙陈列篮 | 参考图完成，未建模 |
| MG03 | 圣诞饰品陈列架 | 参考图完成，未建模 |
| MG04 | 热饮服务托盘 | 参考图完成，未建模 |
| WG01 | 铁路货车（计划空载与礼物载货） | 参考图完成，未建模 |

原计划RF01单独生成因Tripo积分不足被拒，当前交付的是MT02母体的Blender派生岩壁。此前12栋功能建筑与I1地图仍在[v0.1.0](https://github.com/Tino466/clockwork-town-models/releases/tag/v0.1.0)中；本说明不把它们冒充为本次新环境模型。
