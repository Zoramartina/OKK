# 直播源清洗报告

生成时间：2026-12-18 07:23 (UTC+8)

| 指标 | 数值 |
| --- | --- |
| 原始条目 | 1532 |
| 实测通过 | 501 |
| 未通过校验（保留待核） | 71 |
| 本机判定不可达 | 960 |
| 写入订阅 | 572 |
| 有效频道数 | 508 |
| 平均响应 | 1057 ms |

## 保留但未校验

| 频道 | 原因 |
| --- | --- |
| 汶川新闻综合 | 播放列表停滞（循环回放） |
| 东方卫视 | 播放列表停滞（循环回放） |
| 民视 | 非 http(s) 协议（rtmp） |
| 台视 | 非 http(s) 协议（rtmp） |
| 中视 | 非 http(s) 协议（rtmp） |
| 华视 | 非 http(s) 协议（rtmp） |
| 三立戏剧 | 播放列表停滞（循环回放） |
| 非凡新闻 | 非 http(s) 协议（rtmp） |
| 东森超视 | 非 http(s) 协议（rtmp） |
| MOMO TV | 非 http(s) 协议（rtmp） |
| 纬来日本 | 非 http(s) 协议（rtmp） |
| 纬来体育 | 非 http(s) 协议（rtmp） |
| 纬来育乐 | 非 http(s) 协议（rtmp） |
| 纬来精采 | 播放列表停滞（循环回放） |
| TVBS新闻台 | 播放列表停滞（循环回放） |
| 八大戏剧台 | 点播列表（非直播） |
| ASTRO AOD | 播放列表停滞（循环回放） |
| DAZN体育1 | 非 http(s) 协议（rtmp） |
| DAZN体育2 | 非 http(s) 协议（rtmp） |
| NewTV 超级综艺 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 金牌综艺 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 魅力潇湘 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 古装剧场 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 怡伴健康 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 潮妈辣婆 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 军旅剧场 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 军事评论 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 中国功夫 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 农业致富 | IPv6 源，Actions 无 IPv6 无法校验 |
| NewTV 家庭剧场 | IPv6 源，Actions 无 IPv6 无法校验 |

## 本机判定不可达（节选）

| 频道 | 状态 | 地址 |
| --- | --- | --- |
| CCTV-9 | 连接超时 | `https://v4-e6b1c5baf4e240fe63adbf68dda23435.livehwc4.com/play.kankanli` |
| CCTV-16 | 返回非流内容 | `http://74.91.26.218:82/live/cctv16hd.m3u8` |
| CCTV4K真4K | 连接被拒 | `http://vip1.xinketongxun.fun:8082/tsfile/live/1026_1.m3u8` |
| CEC国际教育 | 连接超时 | `http://play.cec-tv.com.cn/channel/cec-tv3.m3u8` |
| CEC国际旅游 | 连接超时 | `http://play.cec-tv.com.cn/channel/cec-tv2.m3u8` |
| CEC汉语文化 | 连接超时 | `http://play.cec-tv.com.cn/channel/cec-tv1.m3u8` |
| 安多卫视 | 域名解析失败 | `https://liveout.xntv.tv/a65jur/96iln2.m3u8` |
| 海南卫视 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=hnws` |
| 湖南卫视4K | 复核仍失败（HTTP 403（限流/地区限制）） | `http://101.35.240.114:88/live.php?id=湖南卫视4K` |
| 黑龙江卫视 | URLError | `https://idclive.hljtv.com:4430/live/hljws_own.m3u8` |
| 黑龙江农业科教频道 | URLError | `https://idclive.hljtv.com:4430/live/hljgg_hd.m3u8` |
| 黑龙江文体 | URLError | `https://idclive.hljtv.com:4430/live/hljwy_hd.m3u8` |
| 黑龙江都市 | URLError | `https://idclive.hljtv.com:4430/live/dushi_hd.m3u8` |
| 绍兴电视台公共 | 连接超时 | `http://live.shaoxing.com.cn/video/s10001-sxtv2/index.m3u8?%E5%85%B3%E6` |
| 山东教育 | HTTP 404 | `https://test1.live.sdetv.com.cn/live/dianshizhibo/playlist.m3u8` |
| 新野综合 | 复核仍失败（HTTP 403（限流/地区限制）） | `http://tvpull.dxhmt.cn:9081/tv/11329-1.m3u8` |
| 永城综合 | 复核仍失败（HTTP 403（限流/地区限制）） | `http://tvpull.dxhmt.cn:9081/tv/11481-1.m3u8` |
| 荥阳综合 | 复核仍失败（HTTP 403（限流/地区限制）） | `http://tvpull.dxhmt.cn:9081/tv/10182-1.m3u8` |
| 海南公共 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=ggpd` |
| 海南少儿 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=sepd` |
| 海南文旅 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=wlpd` |
| 海南新闻 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=xwpd` |
| 海南自贸 | HTTP 404 | `http://nn.7x9d.cn/地方台8563/海南.php?id=jjpd` |
| 剑阁综合 | 连接超时 | `https://m3u8.channel.dzsm.com/nmip-media/channellive/channel105549/pla` |
| 广元公共 | 连接超时 | `https://m3u8.channel.dzsm.com/nmip-media/channellive/channel101257/pla` |
| 广元综合 | 连接超时 | `https://m3u8.channel.dzsm.com/nmip-media/channellive/channel100999/pla` |
| 旺苍新闻综合 | URLError | `http://channel.wcrmt.cn:80/nmip-media/channellive/channel105268/playli` |
| 朝天综合 | 连接超时 | `https://m3u8.channel.dzsm.com/nmip-media/channellive/channel104601/pla` |
| 泸县新闻综合 | HTTP 504 | `https://m3u8channel.ganzitv.com/nmip-media/channellive/channel1/playli` |
| 易门综合 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://zb-live.ynurl.com/yimen/3b75a2f9-7941-46b7-992d-a9796fbca5fe.m` |
| 通海电视台 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://zb-live.ynurl.com/tonghai/3bfe3a9e-48e6-4c1e-8770-1df66447cc6c` |
| 西宁新闻综合 | 域名解析失败 | `https://liveout.xntv.tv/a65jur/96iln2.m3u8?zqinghd` |
| 宁夏公共 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://hls.ningxiahuangheyun.com/live/nxgg1M.m3u8` |
| 宁夏文旅 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://hls.ningxiahuangheyun.com/live/nxwl1M.m3u8` |
| Astro AEC | 域名解析失败 | `http://cdn3.123.rr.kg/stream/live/aec/` |
| HOY TV | 域名解析失败 | `http://cdn.123.rr.kg/163189/hoy` |
| HOY国际财经台 | 连接超时 | `https://cdn11.163189.xyz/163189/hoy76` |
| HOY资讯台 | 域名解析失败 | `http://cdn.123.rr.kg/163189/hoy78` |
| LIVE三立 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/setnewsrtmp/playlist.m3u8` |
| NOW新闻台 | 域名解析失败 | `http://cdn.123.rr.kg/163189/now` |
| RTHK31 | 域名解析失败 | `http://cdn.123.rr.kg/163189/rthk31` |
| RTHK32 | 域名解析失败 | `http://cdn.123.rr.kg/163189/rthk32` |
| TVB Plus(WebVTT字幕) | 域名解析失败 | `http://cdn10.123.rr.kg/163189/tvbp/` |
| TVB1 | 域名解析失败 | `http://cdn6.123.rr.kg/163189/tvb1` |
| TVBJ1 | 域名解析失败 | `http://cdn6.123.rr.kg/163189/j1` |
| TVBS新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/tvbsnewsqt/playlist.m3u8` |
| TVB亚洲武侠 | 域名解析失败 | `http://cdn6.123.rr.kg/163189/yzwx` |
| TVB星河1 | 域名解析失败 | `http://cdn3.123.rr.kg/stream/live/tvbxh/` |
| TVB星河2 | 域名解析失败 | `http://cdn6.123.rr.kg/163189/tvbxh` |
| TVB星河3 | 域名解析失败 | `http://cdn10.123.rr.kg/163189/xinghe/` |
| ViuTVsix | 域名解析失败 | `http://cdn10.123.rr.kg/163189/viu6/` |
| 三立新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/iNEWS/playlist.m3u8` |
| 东森新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/EBCNews/playlist.m3u8` |
| 中天新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/CtiNEWS1/playlist.m3u8` |
| 中视新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/ctvnewsqt/playlist.m3u8` |
| 千禧经典台 | 域名解析失败 | `http://cdn3.123.rr.kg/stream/live/tvbc/` |
| 华丽翡翠台(新加坡) | 域名解析失败 | `http://cdn3.123.rr.kg/stream/live/jade/` |
| 华丽翡翠台1 | 域名解析失败 | `http://cdn6.123.rr.kg/163189/hlfct` |
| 华视新闻 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://d2jc41c1shgcol.cloudfront.net/live/ctsnewsqt/playlist.m3u8` |
| 好消息综合台 | 复核仍失败（HTTP 403（限流/地区限制）） | `https://dqhxk7sbp7xog.cloudfront.net/hls-live/goodtv/_definst_/liveeve` |
| … | 另有 900 条 | |

## 移出订阅的原因

| 原因 | 条数 |
| --- | --- |
| 连接超时 | 235 |
| HTTP 404 | 155 |
| 连接被拒 | 126 |
| 域名解析失败 | 93 |
| 复核仍失败（HTTP 403（限流/地区限制）） | 86 |
| TLS 握手失败 | 72 |
| URLError | 56 |
| HTTP 500 | 42 |
| 返回非流内容 | 32 |
| HTTP 502 | 23 |
| HTTP 302 | 16 |
| HTTP 418 | 8 |
| HTTP 523 | 5 |
| HTTP 400 | 3 |
| HTTP 503 | 2 |

完整逐条清单见 `removed.tsv`（960 条）。
未通过校验但未判死的源另存于 `pending.m3u`，需要时可自行加回。

## 判定边界

报告只反映**跑清洗那台机器的网络**能连到什么，不是源站的最终状态。
403/429 里常混着出口 IP 限流或网络策略拦截——典型特征是 1ms 返回、空响应体、
没有 Server 头，TCP 甚至从未真正建连。这类不算源站判死，换个网络或播放器可能照样能播。
移出的条目都在 `removed.tsv` 留了完整地址和原始属性，确认某条其实能播时可直接加回。
