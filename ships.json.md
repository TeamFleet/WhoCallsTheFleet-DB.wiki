# 舰娘数据

`id` 游戏内舰娘ID

`no` 游戏内图鉴ID，可能不存在

`name` 名称
* `ja_jp` 日文
* `ja_kana` 日文假名
* `ja_romaji` 日文罗马音
* `zh_cn` 简体中文
* `suffix` 名称后缀ID -> `ship_namesuffix.json`

`type` 舰种ID -> `ship_types.json`

`class` 舰级ID -> `ship_classes.json`

`class_no` 舰级番号

`series` 改修系列ID -> `ship_series.json`

`base_lvl` 该改装版本的基础等级

`buildtime` 建造时间，分钟

`rare` 稀有度

`stat` 属性
* `fire` 火力
* `fire_max` 火力，最大值
* `torpedo` 雷装
* `torpedo_max` 雷装，最大值
* `aa` 对空
* `aa_max` 对空，最大值
* `asw` 对潜
* `asw_max` 对潜，99级时
* `hp` 耐久
* `hp_max` 耐久，婚后最大值，有可能大于婚后理论值，以婚后理论值为准
* `armor` 装甲
* `armor_max` 装甲，最大值
* `evasion` 回避
* `evasion_max` 回避，99级时
* `los` 索敌
* `los_max` 索敌，99级时
* `luck` 运
* `luck_max` 运，最大值
* `carry` 总搭载量
* `speed` 航速
  * `5` 低速
  * `10` 高速
* `range` 射程
  * `1` 短
  * `2` 中
  * `3` 长
  * `4` 超长

* `consum` 最大消耗
  * `fuel` 油耗
  * `ammo` 弹耗

* `slot` 装备格 & 每格搭载
  * 元素数量表示有多少装备格
  * 每个数字表示该格搭载量

* `equip` 默认装备
  * 对应装备格

* `lines` 台词
  * `start` 入手台词

* `scrap` 废弃所得资源
  * 按顺序资源为：油、弹、钢、铝

* `modernization` 近代化改修（合成）所得属性
  * 按顺序资源为：火力、雷装、对空、装甲、运

* `remodel` 改装信息
  * `prev` 改装前舰娘ID
  * `next` 改装后舰娘ID
  * `next_lvl` 改装所需等级
  * `loop` 改装后可循环改装

* `remodel_cost` 改装消耗
  * `ammo` 弹耗
  * `steel` 钢耗

* `additional_item_types` 额外可装备类型ID -> `item_types.json`

* `rels` 相关信息
  * `cv` 声优ID -> `entities.json`
  * `illustrator` 画师ID -> `entities.json`

* `links` 相关链接
  * `name` 链接名
  * `url` 链接地址