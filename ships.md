# 舰娘数据

* `id` 游戏内舰娘ID
* `no` 游戏内图鉴ID
* `name` 名称
  * `ja_jp` 日文
  * `ja_kana` 日文假名
  * `ja_romaji` 日文罗马音
  * `zh_cn` 简体中文
  * `suffix` 名称后缀ID -> `ship_namesuffix`
* `type` 舰种ID -> `ship_types`
* `class` 舰级ID -> `ship_classes`
* `class_no` 舰级编号（XX级N号舰）
* `series` 改修系列ID -> `ship_series`
* `base_lvl` 该改装版本的基础等级
* `buildtime` 建造时间，分钟
* `rare` 稀有度
* `stat` 属性
  * `fire` 火力
  * `fire_max` 火力最大值
  * `torpedo` 雷装
  * `torpedo_max` 雷装最大值
  * `aa` 对空
  * `aa_max` 对空最大值
  * `asw` 对潜
  * `asw_max` 对潜99级时
  * `hp` 耐久
  * `hp_max` 耐久最大值，有可能大于婚后理论值，此时以婚后理论值为准
  * `armor` 装甲
  * `armor_max` 装甲最大值
  * `evasion` 回避
  * `evasion_max` 回避99级时
  * `los` 索敌
  * `los_max` 索敌99级时
  * `luck` 运
  * `luck_max` 运最大值
  * `carry` 总搭载量
  * `speed` 航速
  * `range` 射程
* `consum` 最大消耗
  * `fuel` 油耗
  * `ammo` 弹耗
* `slot` [number] 装备格 & 每格搭载
  * length表示装备格数
  * 每个元素数字表示该格搭载量
* `equip` [number || object] 默认装备
  * 对应装备格，如果为 number，表示装备ID -> `equipments`，如果为 object：
    * `id` -> `equipments`
    * `star` 初始改修星级
* `lines` 台词
  * `start` 入手台词
* `scrap` [number] 废弃所得资源
  * 按顺序资源为：油、弹、钢、铝
* `modernization` [number] 近代化改修（合成）所得属性
  * 按顺序资源为：火力、雷装、对空、装甲、运
* `remodel` 改装信息
  * `prev` 改装前舰娘ID -> `ships`
  * `prev_loop` 可反复向前改装
  * `next` 改装后舰娘ID -> `ships`
  * `next_lvl` 改装所需等级
  * `next_loop` 可反复向后改装
* `remodel_cost` 改装消耗
  * `ammo` 弹耗
  * `steel` 钢耗
* `additional_item_types` [number] 额外可装备类型ID -> `item_types`
* `rels` 相关信息
  * `cv` 声优ID -> `entities`
  * `illustrator` 画师ID -> `entities`
* `links` 相关链接
  * `name` 链接名
  * `url` 链接地址
* `capabilities` 额外能力
  * `count_as_landing_craft` 算作：登陆艇
  * `count_as_night_operation_aviation_personnel` 算作：夜间航空要员
  * `participate_night_battle_when_equip_swordfish` 当装备剑鱼时可参与夜战