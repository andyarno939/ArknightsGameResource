# ArknightsGameResource

## 明日方舟常用素材

- `version` / `version.json`：游戏资源版本号（`resVersion` / `clientVersion`）与资源统计信息，可用于判断是否需要同步更新
- `gamedata/excel`：全量游戏数据表（`character_table`、`item_table`、`stage_table`、`building_data`、`skill_table`、`skin_table`、`enemy_handbook_table`、`range_table`、`crisis_v2_table` 等全部数据表与 `data_version.txt`）
- `gamedata/levels`：关卡详细数据（含地形 `tileKey`、预置单位 `predefines`、路径 `routes`、波次 `waves`、相机坐标 `view` 以及 `enemydata/enemy_database.json` 全敌人属性数据库）
- `gamedata/buff_table.json`、`gamedata/battle`、`gamedata/building`、`gamedata/art`、`gamedata/levelscripts`：全局 Buff、战斗配置、基建与图鉴配置表
- `gamedata/story`、`gamedata/[uc]lua`：剧情对话文本与配置脚本
- `avatar`：干员、召唤物与装置头像（`180x180` RGBA PNG）
- `portrait`：干员半身像（`180x360` RGBA PNG）
- `item`：游戏物品与材料图标（`183x183` RGBA PNG，含稀有度底框）
- `item_raw`：未叠加底框的纯透明底独立物品与材料前景图标（`180x180` RGBA PNG）
- `item_bg`：物品 1~6 星通用稀有度品质底框（`sprite_item_r1.png` ~ `sprite_item_r6.png`，`183x183` RGBA PNG）
- `enemy`：敌人头像图标（`158x158` RGBA PNG）
- `building_skill`：基建技能图标（`36x36` RGBA PNG）
- `skills`：干员战斗技能图标（`128x128` RGBA PNG）
- `levels.json`：关卡地形网格与 3D 相机视角坐标（标准 JSON 数组，每关单行紧凑排版）
- `levels.jsonl`：关卡地形网格与 3D 相机视角坐标（JSON Lines 紧凑编码）

## 声明

本项目所有静态资源，版权均属于 Arknights/上海鹰角网络科技有限公司，仅用于学习和交流，侵删。
