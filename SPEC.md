# 技术规格 · hanzi-glyphs

使用说明见 [README.md](README.md)，许可与署名见 [LICENSES.md](LICENSES.md)。本文件只定义数据格式。

## `glyphs.csv`

一行一件字形。UTF-8，首行表头，空值留空。

| 列 | 说明 |
|---|---|
| `layer` | 书体层键，共 13 个（见 README「书体层」） |
| `path` | 层内文件名；字形文件在 `glyphs/<layer>/<path>` |
| `modern_char` | 对应的现代汉字；没有可靠对应时为空 |
| `unicode` | `modern_char` 的 6 位大写十六进制码位；与 `modern_char` 同有或同空 |
| `source` | 来源代码，见下文 |
| `source_ref` | 来源内的条目标识 |
| `source_url` | 来源地址 |
| `license` | 该件许可：`CC0-1.0`、`CC-BY-4.0` 或 `OFL-1.1`；逐件取值，不能按层推断 |

`(layer, path)` 在表内唯一，是每件字形的键。

## `quality.csv`

列为 `layer,path,quality,note`，与 `glyphs.csv` 逐行对应。`note` 目前全部为空。

| `quality` | 含义 |
|---|---|
| `byte-verified` | 与上游 SVG 逐字节一致 |
| `metric-passed` | 位图描摹件，描摹指标达标（非人工核验） |
| `watermark-stripped` | 只删除了上游件里的近白色角标，其余与上游一致 |
| `unverified` | 没有上述证据 |

## 来源代码 `source`

| 代码 | 来源 |
|---|---|
| `zdic-` 开头 7 个 | 汉典（zdic.net）：`jiaguwen` `jinwen` `zhuanshu` `lishu` `qinwenzi` `chuwenzi` `chuanchao` |
| `xxt-` 开头 7 个 | 中研院「小學堂」：`jiaguwen` `jinwen` `xiaozhuan` `lishu` `chuwenzi` `chuanchao` `qinwenzi` |
| `jgw-parametric-0.3` | Oracle Bone Glyphs: Parametric Vector Dataset (v0.3) |
| `font-` 开头 6 个 | OFL 字体轮廓：`mashanzheng` `zhimangxing` `liujianmaocao` `noto-serif-sc` `noto-serif-tc` `chiron-hei-hk` |

## `manifest.json`

记录名称、版本、生成日期、总行数、逐层件数、质量分布，以及用于校验的哈希：

- `sha256`：`glyphs.csv` 与 `quality.csv` 的 SHA-256。
- `assets_count`、`assets_sha256`：字形文件的件数与聚合哈希。算法：每件取 SHA-256，按 `layer/path` 排序，
  每行写成 `layer/path`、制表符、该件的 SHA-256，各行用换行连接（末尾不加换行），对整段取 SHA-256。
