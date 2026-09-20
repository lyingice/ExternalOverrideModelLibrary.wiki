*中文*  ·  [中文](Home-zh) | [English](Home-en)

---

# eoml — 外部覆盖模型库

**在渲染期给物品图标叠加图层。** 由资源包驱动，**不需要写任何代码**。

跨加载器库，支持 **1.20.1 (Forge)**、**1.21.1 (NeoForge)**、**26.1.2 (NeoForge)**。

> **这是库，不是内容模组。** 单独装它不会有任何变化 —— 它是给资源包和其它模组用的**前置**。
> 想马上看到效果，直接跳到[快速开始](#快速开始)。

---

## 目录

- [概述](#概述)
- [安装](#安装)
- [快速开始](#快速开始)
- [参考：图层规则](#参考图层规则)
- [参考：图案型纹饰](#参考图案型纹饰)
- [参考：物品与模型覆盖](#参考物品与模型覆盖)
- [客户端还是服务端](#客户端还是服务端)
- [开发者：扩展 eoml](#开发者扩展-eoml)
- [常见问题](#常见问题)

---

## 概述

原版的物品图标是一张图。eoml 让它变成**可以叠加的多层**，而且每层都能带条件。

```jsonc
// assets/mymod/eoml/layers/runeblade.json —— 放进资源包即可
{
  "targets": ["mymod:runeblade", "#minecraft:swords"],

  "layers": [
    { "sprite": "mymod:runes/base_glow" },

    { "sprite": "mymod:runes/drawn_crown",
      "when": { "type": "eoml:item_property", "property": "minecraft:pull", "min": 0.65 } }
  ]
}
```

图层是**累加**的，列表顺序就是绘制顺序。条件可以用
`all_of` / `any_of` / `none_of` 组合。

### 四种能力

| 能力 | 做什么 | 数据位置 |
|---|---|---|
| **图层规则** | 给任意物品图标叠加任意多层，可带条件 | `assets/<ns>/eoml/layers/` |
| **图案型纹饰** | 接管某个原版纹饰图案，换成自己的贴图层 | `assets/<ns>/eoml/trim_patterns/` |
| **物品覆盖** | 按条件整个切换物品模型 | `assets/<ns>/overrides/item/` |
| **模型覆盖** | 把外部模型 JSON 交给原版模型加载器 | `assets/<ns>/models/` |

全部数据都从**资源栈**读取，所以在 `ResourceManager` 看来各来源完全平等，
谁生效由原版资源包优先级决定。

---

## 安装

1. 下载对应版本的 eoml，放进 `mods/`；
2. 启动游戏（1.20.1 用 Forge 47.x，1.21.1 用 NeoForge 21.1.x，26.1.2 用 NeoForge 26.1.x）。

**装完不会有任何变化**，这是正常的。接下来需要一个资源包。

---

## 快速开始

三步，五分钟。

### 第一步：建资源包骨架

```
你自己的资源包/
  pack.mcmeta
  assets/demo/eoml/layers/
```

`pack.mcmeta` 的内容按版本填：

| 版本 | 写法 |
|---|---|
| 1.20.1 | `{"pack":{"description":"demo","pack_format":15}}` |
| 1.21.1 | `{"pack":{"description":"demo","pack_format":34}}` |
| 26.1.2 | `{"pack":{"description":"demo","min_format":[84,0],"max_format":84}}` |

> 26.1.2 **不再用 `pack_format`**。只写它会显示成"损坏"。

### 第二步：写一条规则

`assets/demo/eoml/layers/sword.json`：

```json
{
  "targets": ["minecraft:diamond_sword"],
  "layers": [
    { "sprite": "minecraft:item/stick" }
  ]
}
```

贴图先直接用原版已有的 `minecraft:item/stick`，省掉画图和改图集，**先把路走通**。

### 第三步：进游戏

启用资源包 → 手里拿钻石剑 → 剑上应该多出一根木棍。改完 JSON 按 <kbd>F3</kbd>+<kbd>T</kbd> 重载。

**没变化就看日志里的 `eoml`：**

- 「载入 N 条图层规则」—— 规则读到了
- 「targets 引用了不存在的物品 id」—— 物品名写错了
- 「找不到图层叶子模型」—— 贴图路径写错了
- 什么都没有 —— 资源包没启用，或目录层级不对

---

## 参考：图层规则

`assets/<ns>/eoml/layers/<任意名>.json`

| 字段 | 说明 |
|---|---|
| `targets` | `"#ns:tag"` 或 `"ns:item"`，命中任一即适用 |
| `layers` | 要叠加的层，**列表顺序即绘制顺序** |
| `layers[].sprite` | 图集里的精灵名 |
| `layers[].when` | 条件，不写即无条件 |
| `priority` | 多条规则同时命中时的先后，默认 0 |

所有层共用同一深度（z 7.5~8.5），所以是**靠顺序决定谁盖住谁**，不是"浮在上面"。

### 条件类型

| `type` | 字段 | 说明 |
|---|---|---|
| `eoml:always` | — | 永远为真 |
| `eoml:variable_equals` | `name`, `value` | 变量等于某值 |
| `eoml:variable_range` | `name`, `min?`, `max?` | 变量落在**闭区间** |
| `eoml:item_property` | `property`, `min?`, `max?` | 原版**与模组**注册的物品属性 |
| `eoml:item_in` | `selectors` | 命中任一标签/物品 |
| `eoml:all_of` / `any_of` / `none_of` | `conditions` | 与 / 或 / 非 |

### 内置变量

不用注册，引擎按需解析：

| 变量 | 取值 |
|---|---|
| `item` | 物品注册名，如 `minecraft:diamond_sword` |
| `tag:<标签名>` | `"true"` / `"false"` |
| `property:<属性名>` | 该物品属性的当前值 |

### 三个容易踩的坑

**① 属性依赖世界上下文时，背包里永远是 0。**

`pulling` / `pull` / `brushing` 这类属性必须**手持**该物品才看得到效果 ——
快捷栏和背包的渲染路径不传实体。`damage` / `count` 不受影响。

**② `damage` 是"已消耗比例"，越大越接近损坏。**

钻石剑最大耐久 1561，最小步进约 `0.00064`。想表达"只要用过"，
用极小下界（如 `0.0001`）—— 写 `0.01` 意味着要砍满 16 下。

**③ 引用标签前先确认它存在。**

引用了不存在的标签时规则**永远不命中**，表现和"条件恰好不满足"一模一样。
（原版 1.21.1 的 128 个物品标签里只有 `arrows` 和 `swords`，并没有 `bows`。）

---

## 参考：图案型纹饰

`assets/<ns>/eoml/trim_patterns/<任意名>.json`

```jsonc
{
  "pattern": "tcr:core",
  "layer": "tcr:trims/items/core_<slot>_trim_<material>",
  "groups": [
    { "name": "sword", "items": ["#minecraft:swords"] },
    { "name": "axe",   "items": ["#minecraft:axes"],
      "layer": "tcr:trims/items/core_axe_special_<material>" }
  ]
}
```

| 占位符 | 取值 |
|---|---|
| `<slot>` | 命中的组名 |
| `<material>` | 纹饰材质的 assetName |
| `<pattern>` | 图案注册名的路径部分 |
| `<base>` | 底图贴图名的最后一段（弓这类多段贴图用） |

**两级图层**：顶层 `layer` 是默认值，`groups[].layer` 是组内覆盖。
两者都没有的组会在**解析期**报错，不会静默不显示。

**还需要自己做的**：图案层贴图本身，以及把它声明进
`assets/minecraft/atlases/blocks.json`（图集在启动期装配，数据包代替不了）。

> 26.1.2 暂不支持 `<slot>` 与 `<base>`（渲染期拿不到底图精灵与装备槽信息）。

---

## 参考：物品与模型覆盖

### 物品覆盖

`assets/<ns>/overrides/item/<路径>.json` —— 按条件整个切换物品模型。

**1.20.1 / 1.21.1**（与原版模型 JSON 的 `overrides` 段一致）：

```json
{
  "overrides": [
    { "predicate": { "minecraft:damage": 0.25 }, "model": "demo:item/sword_chipped" }
  ]
}
```

**26.1.2**（原版 `items` 同款格式）：

```json
{
  "model": { "type": "minecraft:model", "model": "demo:item/custom_sword" }
}
```

> 路径相同、内容不同是刻意的：物品模型机制在 1.21.4 被整体重写，
> 同一份资源包本来也不可能跨版本通用。

### 模型覆盖

直接用原版路径 `assets/<ns>/models/...` 即可 —— 这本来就是原版机制。
eoml 额外提供了「把 `config/eoml/overrides/` 当资源包注入」这条捷径。

---

## 客户端还是服务端

**实际上只需要客户端。** 全部定义都在客户端本地，
所以**原版服务器也能用** —— 不需要服务端装模组，也不需要数据包。

---

## 开发者：扩展 eoml

其它模组可以把自定义概念注册成**变量**，之后资源包作者**不用写代码**就能用它写条件。

```java
// 在你的 @Mod 构造器里
EomlPlugins.register(new MyEomlPlugin());

public final class MyEomlPlugin implements EomlPlugin {
    @Override public String name() { return "mymod:runes"; }
    @Override public void onLoad() {
        EomlLayers.registerVariableProvider((stack, sink) -> {
            Rune rune = stack.get(MyRunes.RUNE);
            if (rune != null) sink.put("rune", rune.type().getPath());
        });
    }
}
```

插件在 `FMLLoadCompleteEvent` 时被调用 —— 那时**所有模组**的构造器都跑完了，
不存在顺序问题。单个插件抛异常只影响它自己。

### 跨版本：哪些类三个版本同名

| 包 | 三版同名 | 能否共用代码 |
|---|---|---|
| `com.lyingice.eoml.api`（`EomlPlugin` / `EomlPlugins`） | ✅ | ✅ |
| `com.lyingice.eoml.api.layer`（`LayerVariables` / `LayerCondition` / `LayerConditionRegistry`） | ✅ | ✅ 条件类型**只用字符串**，可写版本无关的代码 |
| `com.lyingice.eoml.client.layers`（`EomlLayers`） | ✅ | ✅ 调用点可共用 |
| `<loader>.client.layers`（`LayerEngine` 等） | ❌ | ❌ 实现细节，不是公开 API |

**典型结构**：条件类型写一份放公共源集，变量提供者的**实现**按版本各写一份
（它要读 NBT 或数据组件，这是 Minecraft 自己的差异）。

完整 API 与三个版本的行为差异见仓库里的 `README.md`。

---

## 常见问题

**装了没反应？**
正常。eoml 自己不带内容，必须有资源包提供定义。

**规则写了但不生效？**
① 资源包启用了吗，按过 <kbd>F3</kbd>+<kbd>T</kbd> 吗 → ② 日志搜 `eoml` 有没有载入报告
→ ③ 有没有"物品 id 不存在"警告 → ④ 有没有"找不到图层叶子模型"警告。

**拉了弓但图标上的层不动？**
拉弓进度这类属性必须**手持**物品才会被求值。

**方块能加图层吗？**
不能，这项功能只针对物品图标。方块走 `models/` 的原版路径。

**能放进整合包吗？**
可以，无需申请。

---

## 链接

- 仓库：<!-- TODO -->
- 问题反馈：<!-- TODO -->
- 许可证：<!-- TODO -->
