# 直播源清洗报告

生成时间：2026-12-29 10:19 (UTC+8)

| 指标 | 数值 |
| --- | --- |
| 原始条目 | 308 |
| 实测通过 | 234 |
| 未通过校验（保留待核） | 58 |
| 本机判定不可达 | 16 |
| 写入订阅 | 292 |
| 有效频道数 | 292 |
| 平均响应 | 1303 ms |

## 保留但未校验

| 频道 | 原因 |
| --- | --- |
| 安多卫视 | 域名解析失败 |
| 湖南卫视4K | 复核仍失败（HTTP 403（限流/地区限制）） |
| 黑龙江卫视 | URLError |
| 河北公共 | HTTP 302 |
| 河北农民 | HTTP 302 |
| 河北少儿 | HTTP 302 |
| 河北影视 | HTTP 302 |
| 河北经济 | HTTP 302 |
| 河北都市 | HTTP 302 |
| 汾西综合 | TLS 握手失败 |
| 哈尔滨娱乐 | URLError |
| 哈尔滨影视 | URLError |
| 哈尔滨新闻综合 | URLError |
| 哈尔滨生活 | URLError |
| 哈尔滨资讯 | URLError |
| 哈尔滨都市咨询 | URLError |
| 黑龙江农业科教频道 | URLError |
| 黑龙江文体 | URLError |
| 黑龙江都市 | URLError |
| 绍兴电视台公共 | 连接超时 |
| 新野综合 | 复核仍失败（HTTP 403（限流/地区限制）） |
| 永城综合 | 复核仍失败（HTTP 403（限流/地区限制）） |
| 荥阳综合 | 复核仍失败（HTTP 403（限流/地区限制）） |
| 剑阁综合 | 连接超时 |
| 广元公共 | 连接超时 |
| 广元综合 | 连接超时 |
| 旺苍新闻综合 | URLError |
| 朝天综合 | 连接超时 |
| 易门综合 | 复核仍失败（HTTP 403（限流/地区限制）） |
| 通海电视台 | 复核仍失败（HTTP 403（限流/地区限制）） |

## 本机判定不可达（节选）

| 频道 | 状态 | 地址 |
| --- | --- | --- |
| 海南卫视 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=hnws` |
| 重庆新闻 | 返回非流内容 | `http://38.75.136.137:98/gslb/dsdqpub/cqxw.m3u8?auth=testpub` |
| 任丘综合 | 播放列表停滞（循环回放） | `https://jwcdnqx.hebyun.com.cn/live/rqtv1/1500k/tzwj_video.m3u8` |
| 山东教育 | HTTP 404 | `https://test1.live.sdetv.com.cn/live/dianshizhibo/playlist.m3u8` |
| 海南公共 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=ggpd` |
| 海南少儿 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=sepd` |
| 海南文旅 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=wlpd` |
| 海南新闻 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=xwpd` |
| 海南自贸 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=jjpd` |
| 天祝综合 | 播放列表停滞（循环回放） | `https://play.kankanlive.com/live/1656487214793905.m3u8` |
| 西峰综合 | 播放列表停滞（循环回放） | `https://play.kankanlive.com/live/1683944827526991.m3u8` |
| Fox Sports (1080p) | HTTP 404 | `http://45.184.109.10/live/69393EAE6ADBC65A68F942022362A202/1552.m3u8` |
| Golf Channel (United States) (576p) | HTTP 404 | `https://tvsen6.aynaott.com/golfchannel/index.m3u8` |
| 美亚电影 | 返回非流内容 | `http://iptv.4666888.xyz/iptv2A.php?id=30` |
| Red Bull TV | HTTP 404 | `https://rbmn-live.akamaized.net/hls/live/590964/BoRB-AT/master_1660.m3` |
| RMTV | HTTP 404 | `https://rmtv.akamaized.net/hls/live/2043153/rmtv-es-web/bitrate_3.m3u8` |

## 移出订阅的原因

| 原因 | 条数 |
| --- | --- |
| HTTP 404 | 11 |
| 播放列表停滞（循环回放） | 3 |
| 返回非流内容 | 2 |

完整逐条清单见 `removed.tsv`（16 条）。
未通过校验但未判死的源另存于 `pending.m3u`，需要时可自行加回。

## 判定边界

报告只反映**跑清洗那台机器的网络**能连到什么，不是源站的最终状态。
403/429 里常混着出口 IP 限流或网络策略拦截——典型特征是 1ms 返回、空响应体、
没有 Server 头，TCP 甚至从未真正建连。这类不算源站判死，换个网络或播放器可能照样能播。
移出的条目都在 `removed.tsv` 留了完整地址和原始属性，确认某条其实能播时可直接加回。
