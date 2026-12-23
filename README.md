# OKK 直播源

一个只用 Python 标准库的直播源清洗仓库：`source/` 里放手工维护的源，脚本逐条实测，根目录 `tv.m3u` 是生成的订阅文件，播放器只填这一个地址。

```
https://raw.githubusercontent.com/Zoramartina/OKK/main/tv.m3u
```

## 当前构成

共 **309 条**，按分组：

| 分组 | 条数 | 内容 |
| --- | --- | --- |
| 央视频道 | 28 | CCTV-1~17、CCTV-5+、CCTV4K、CGTN 四个语种、CEC 四个频道，全部为 2026-12-23 复测可播线路 |
| 卫视频道 | 38 | 33 个卫视频道（含三沙、延边、安多、农林）+ 东方/江苏/浙江/深圳/湖南 5 个 4K 版 |
| 地方·各省 | 115 | 22 个省的省市县级台，按省分组 |
| 港澳台频道 | 18 | 翡翠台、明珠台、TVB Plus、TVB星河、千禧经典台、HOY TV/资讯、RTHK31/32、澳门莲花、香港卫视、Astro欢喜台，以及台视新闻等 5 个台湾台 |
| 凤凰卫视 | 1 | 凤凰香港 |
| 体育·赛事台 | 21 | 英文为主：NBC Sports、NHL、beIN XTRA、Cricket Gold、Eurosport、Fox Sports 等 |
| 电影频道 | 38 | CHC 系列、NewTV 五个剧场、天映系列、Cinemax、Showtime、Paramount、Universal、FILMBOX+ 等 |
| 海外频道 | 32 | RT 全系、ABC/CBC/CNA/Newsmax、Arirang、PBS Kids、DLTV、Red Bull TV 等 |
| 其他频道 | 18 | 长影、重温经典、梨园、四海钓鱼、耀才财经等单列频道 |

分类文件在 `dist/`，主订阅 `tv.m3u` 是完整版：

```
dist/cctv.m3u     央视频道 28
dist/weishi.m3u   卫视频道 38
dist/difang.m3u   地方台 115
dist/gangao.m3u   港澳台 + 凤凰 19
dist/sports.m3u   体育 21
dist/movie.m3u    电影 38
dist/haiwai.m3u   海外 32
dist/other.m3u    其他 18
```

## 2026-11-10 合并说明

把 `pending/` 里所有实测通过的源全部并入正式清单，主订阅从 160 条扩到 343 条。

| 来源 | 条数 | 说明 |
| --- | --- | --- |
| `pending/external-lists.m3u` | 188 | 8 个外部列表实测去重后的新增频道 |
| `pending/pending.m3u` | 6 | 凤凰中文、凤凰香港，CCTV 第一/风云/怀旧剧场，CHC 高清电影 |
| 替换 | 1 | 凤凰资讯由 FLV 换成 HLS（`zmgd.zyrnet.com`），原来的 FLV 条目删除 |

合并时剔掉 11 条：`CCTV5+` 与现有 `CCTV-5+` 同频道、`TVB Plus`／`明珠台`／`翡翠台` 的字幕版本与主条目重复、`CGTN记录` 是 `cgtnd.m3u8` 后面挂了残缺参数的重复条目、`🔄抖音艺术` 是随机视频接口不是电视频道。另有 8 条“直播房间”（Twitch、酷狗、抖音主播）本来就没写进 `external-lists.m3u`，也不属于电视频道，没有并入。

体育这一批新增 12 条，其中 Bahrain Sports、Oman Sports、KTV Sport Plus、ACI Sport、Africa 24 Sport、Trace Sports 是阿语/法语/意大利语台，与之前“体育只留英文”的口径不一致。这次按“全部加入”先收进来了，要去掉说一声。

**5 条地址带时效参数**（`txSecret`、`txTime`、`expire`、`sign`）：广州新闻、南国都市、南国都市4K、梨园频道、湖南电影。这类链接几小时后会失效，属于源站行为，不是清洗误判。

## 2026-11-10 并入后复核

并入完成后对全部 346 条做了一次存活复核（TCP → 列表头，失败重试一次），结果 339 条正常、7 条 TCP 不通。逐条结果在 `dist/verify-after-merge.tsv`。

替掉 5 条：

| 频道 | 新地址 |
| --- | --- |
| 江苏卫视 | `198.204.228.26/live/jswshd.m3u8` |
| 东南卫视 | `198.204.228.26/live/dnwshd.m3u8` |
| 广东民生 | `38.75.136.137:98/.../gdgg.m3u8?auth=testpub` |
| 耀才财经 | `v3.mediacast.hk/webcast/bshdlive-pc/playlist.m3u8` |
| Fox Sports | `45.184.109.10/live/.../1552.m3u8` |

删掉 3 条找不到替代的：内蒙古卫视（原地址返回网页不是流，其余候选全超时）、FILMBOX+ Action、Belarus-5。

## 2026-12-23 复核修复（央视 / 港澳台）

全量复测 81 条央视、港澳台与凤凰条目后：26 条活跃、52 条失效、2 条停滞、1 条需请求头。根因是 `cdn*.123.rr.kg` 整个域名不再解析（港澳台 30 余条依赖它）以及 `74.91.26.218`、`107.150.60.122`、`zmgd.zyrnet.com` 等中转失效。

**央视换掉 11 条**：

| 频道 | 新地址 |
| --- | --- |
| CCTV-1 / 2 / 9 / 11 / 13 / 14 / 17 | `shangyan-livod-cdn.cmsrict.com/gitv_live/G_CCTV-N-HQ/G_CCTV-N-HQ.m3u8` |
| CCTV-6 | `63.141.230.178:82/gslb/zbdq5.m3u8?id=cctv6hd` |
| CCTV-16 | `gmxw.7766.org:808/hls/169/index.m3u8` |
| CCTV4K真4K | `63.141.230.178:82/gslb/zbdq5.m3u8?id=cctv4k` |
| CGTN纪录 | `english-livebkali.cgtn.com/live/doccgtn_0.m3u8`（原源循环回放） |

**港澳台**：翡翠台、明珠台、TVB Plus、千禧经典台走 `cdn3.indevs.in`；HOY TV、HOY资讯台、RTHK31、RTHK32 走 `fast.hidns.vip/163189/`；澳门莲花走 `cdn4.skygo.mn` 的 Lotus TV；香港卫视补 `http-user-agent` 与 `http-referer: http://www.hkstv.tv/` 后 200 可播。删除 34 条确认失效且无替代的（TVB1/J1、ViuTVsix、无线新闻、澳视澳门/体育/综艺、东森/中天/三立/民视/华视/中视/TVBS新闻、凤凰中文、凤凰资讯等等）。

**没能补回的**：澳视等 TDM 官方源（`live3.tdm.com.mo`、`globallive.tdm.com.mo`）本机超时；凤凰中文/资讯只剩 master 空壳（子列表 404 或域名解析失败）；ViuTV、无线新闻、HOY76 财经未找到可播线路。

## 文件结构

| 路径 | 说明 |
| --- | --- |
| `source/curated.m3u` | **手工维护区**，309 条精选源，改这里才算数 |
| `archive/` | 早期 1300 条归档，只作追溯，不参与清洗 |
| `tv.m3u` | 生成物，播放器订阅地址，别手改 |
| `dist/` | 分类文件、调整报告、移除清单、逐条核实记录 |
| `pending/` | 已并入正式清单，保留原始文件与核实报告作追溯 |
| `scripts/clean.py` | 清洗脚本，纯标准库 |
| `config.json` | 清洗配置：输入 `source/curated.m3u`，输出 `dist/`，主输出 `tv.m3u` |
| `.github/workflows/clean.yml` | 每周一北京时间 03:00 自动跑一遍 |

## 怎么维护

加频道：往 `source/curated.m3u` 里按 M3U 格式追加，`#EXTINF` 后跟地址，需要 UA 或 Referer 就写 `http-user-agent`、`http-referer` 属性。改完提交，Actions 会重跑清洗；也可以本地跑：

```bash
python scripts/clean.py
```

删频道：直接从 `source/curated.m3u` 删掉对应条目，再跑一次清洗。

不要在 `tv.m3u` 上改，它是生成物，下次清洗会被覆盖。

## 自动清洗

`.github/workflows/clean.yml` 每周一 UTC 19:00（北京时间周一 03:00）跑一次，也支持手动触发；改动 `source/`、`scripts/`、`config.json` 时也会立即触发一次。脚本重新探测 `source/curated.m3u`，结果写回 `tv.m3u` 与 `dist/` 并提交。

CI 是境外 runner，所以分成两档处理：

- **硬失败直接剔除**（`ci_prune_hard_dead: true`）：HTTP 404/410、返回网页而不是流、点播列表（带 `ENDLIST`）、播放列表停滞（循环回放）。这些是内容层面的结论，换网络也一样，移出记录写到 `dist/removed.tsv`。
- **软失败保留待核**（`drop_unverified_in_ci: false`）：连接超时、连接被拒、403/429、域名解析失败、TLS 握手失败。境外连不上不等于境内看不了，比如凤凰中文/资讯、广元公共在本机都正常。这些继续留在 `tv.m3u`，报告里单列。

想按“只要实测通过”严格剔除，在本机跑 `python scripts/clean.py` 即可（本机 `drop_unverified: true` 生效，未通过的全部移出）。

`config.json` 的 `inputs` 写死为 `source/curated.m3u` 单文件，不再扫描整个 `source/`：之前仓库里残留的旧归档副本（`source/tv.m3u`、`online-new.m3u`、`sports.m3u`）会被一并扫进来，单次输入从 343 条虚增到 1532 条。新增源文件时记得把文件名加进 `inputs`。

仓库 Settings → Actions → General 里要把 Workflow permissions 设成 **Read and write**，否则定时任务提交会 403。

## 判定标准

一条源要同时过四关才算可用：

1. TCP 能建连（排除域名解析失败、端口不通）
2. 返回的是播放列表或 TS 流，不是网页、404、403
3. 列表里能追到分片
4. 间隔 12 秒再抓一次，媒体序列号或末尾分片名在前进（排除循环回放的僵尸列表）

“可用”只代表跑清洗这台机器能拉到流。换网络、换播放器，结论可能不同；地方县级台多为地方广电 CDN，跨省访问可能变慢。

## 已知限制

- 343 条里有一批“能拉到流但画面不对”的：2026-11-09 对当时 160 条逐条截帧，发现 13 条是提示页或无信号（江苏卫视4K、福州少儿/生活、Cinemax Classics、美亚电影、清河经济综艺、哈尔滨娱乐/资讯/都市、广西国际、广元公共、汶川、宁夏文旅），逐条见 `dist/content-check.tsv`，这次没有动
- 新并入的 187 条只过了四关探测，没有逐条截帧核实内容；其中港澳台多走第三方中转（`123.rr.kg`、`indevs.in`），稳定性一般
- 5 条带 `txSecret`/`expire`/`sign` 的地址会过期，失效属正常
- TNT Sports、ESPN 英文版：现有公开源 404 或地区限制，没有可用线路
- 央视多数源只返回 media playlist，读不出 `RESOLUTION`，画质按源命名和实测码率判断
