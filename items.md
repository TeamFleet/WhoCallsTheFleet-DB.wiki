# 装备数据

* `id` 游戏内装备ID
* `name` 名称
  * `ja_jp` 日文
  * `ja_kana` 日文假名
  * `ja_romaji` 日文罗马音
  * `zh_cn` 简体中文
* `type` 装备类型ID -> `item_types`
* `type_ingame` [number] 游戏内装备类型
* `rarity` 稀有度
* `craftable` boolean 可开发
* `improvable` boolean 可改修
* `stat` 属性
  * `aa` 对空
  * `armor` 装甲
  * `asw` 对潜
  * `bomb` 爆装
  * `distance` 航程（飞行器专属）
  * `evasion` 回避 / 迎击
  * `fire` 火力
  * `hit` 命中 / 对爆
  * `los` 索敌
  * `range` 射程
  * `torpedo` 雷装
* `dismantle` [number] 分解时获得资源
  * 按顺序资源为：油、弹、钢、铝
* `bonus_on` [object] 装备到特定舰娘时，获得额外属性
  * 数组元素为object
    * `ships` [number] 对应舰娘ID -> `ships`
    * `bonus_stat` 额外获得属性，内容与 `stat` 对应。**注**：此为 _额外_ 属性