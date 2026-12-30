# 花生TV · 数据源仓

花生TV（PeanutTV，Apple TV / Web 应用；前端基于 [LibreTV](https://github.com/LibreSpark/LibreTV) AGPL-3.0 开源项目，后端运行于 Cloudflare Workers）的**公共数据源订阅仓**。

## 这是什么

花生TV 是一个**聚合搜索工具**：它不存储、不制作、不托管任何视频文件，只做两件事——

1. 把用户的搜索词转发给下列第三方公开采集接口（Apple CMS 式 `/api.php/provide/vod`）；
2. 把第三方返回的 m3u8 播放地址交给播放器（VOD 直连优先，失败才走代理回退）。

**内容在采集站，不在花生TV。** 本仓库存放的就是那份「源清单」——它是数据，不是代码：任何用户都可以在应用内「数据源订阅」导入本仓地址，或换成自己的清单。

## 应用内导入地址

```
https://raw.githubusercontent.com/65035059-design/jiutian-sources/main/sources.json
```

应用启动时自动导入并每 24 小时静默刷新（`DEFAULT_SUBSCRIPTIONS` 预置）。

## 点播源清单（16 个）

| # | 源 | 接口 |
|---|---|---|
| 1 | 360资源 | `https://360zy.com/api.php/provide/vod` |
| 2 | U酷88 | `https://api.ukuapi88.com/api.php/provide/vod` |
| 3 | 百度云资源 | `https://api.apibdzy.com/api.php/provide/vod` |
| 4 | 金鹰点播 | `https://jyzyapi.com/provide/vod` |
| 5 | 虎牙资源 | `https://www.huyaapi.com/api.php/provide/vod` |
| 6 | itv_07 厂长 | `https://api.changzhang.tv/api.php/provide/vod` |
| 7 | itv_04 量子8 | `https://lzizy8.com/api.php/provide/vod` |
| 8 | 速播 | `https://subocaiji.com/api.php/provide/vod` |
| 9 | 暴风资源 | `https://bfzyapi.com/api.php/provide/vod` |
| 10 | 非凡资源 | `https://api.ffzyapi.com/api.php/provide/vod` |
| 11 | 天堂资源 | `https://api.dyttcj.com/api.php/provide/vod` |
| 12 | 光速资源 | `https://api.guangsuapi.com/api.php/provide/vod` |
| 13 | itv_09 | `https://dd.jzcbed.xyz/api.php/provide/vod` |
| 14 | itv_05 聚聚 | `https://caiji.jjzyapi.com/api.php/provide/vod` |
| 15 | 豪华资源 | `https://hhzyapi.com/api.php/provide/vod` |
| 16 | 红牛3 | `https://www.hongniuzy3.com/api.php/provide/vod` |

## 直播源

`sources.json` 内含 30 个直播源（含 EPG），由公开 m3u 聚合清单驱动。

## 免责声明 / Takedown 政策

- 花生TV 与本仓库**不存储、不制作任何视频内容**，仅提供第三方公开接口的聚合搜索与播放能力；播放地址、视频分片均来自第三方源站。
- 版权方或权利人认为某一源侵权：**提交 Issue**（本仓公开台账）即可，运营方承诺 **72 小时内**从清单移除或替换该源，并在 `TAKEDOWNS.md` 留痕。
- 源清单为公共数据，欢迎 fork / PR / 替换。
- 运营纪律：免费、无广告、无会员（无「以营利为目的」定性）；VOD 播放直连优先，Worker 仅作错误回退，不做服务端视频缓存。

## 台账

见 [`TAKEDOWNS.md`](./TAKEDOWNS.md)。
