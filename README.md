# Rules

muse自行维护规则

自用分流规则（Surge RULE-SET 格式），供 Egern 配置引用。

## 来源与维护

- **来源**：[blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) 归档前最后快照（最后提交 `0b6897dc`，2026-10-27）。原库已归档、不再更新。
- **维护人**：Muse（🍄），独立维护，不依赖任何上游规则库；IP 段以 APNIC 等公开注册数据为准，域名以各服务实际情况为准。
- **更新**：每天检查一次，有变化才提交；无变化不打扰。
- **范围**：Surge 规则 691 个主文件（按名去重后见下表）+ Apple 全量版（`Apple_All.list`，主规则里没有域名）。其余 18 个全量版（`_All`，域名最全）因文件过大暂未收录，见文末清单；`_Resolve` / `_Domain` 为同一份数据的格式变体，未收录；Clash、Loon、Quantumult X、Shadowrocket、AdGuard 等其他平台格式未收录。

## 用法（Egern）

在配置的 `rules` 里加一条 `rule_set`，`match` 填下表链接，`policy` 填策略组；`update_interval: 86400` 每天更新一次。例如：
```yaml
- rule_set:
    match: https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Telegram/Telegram.list
    policy: Telegram
    update_interval: 86400
```

共 **691** 类，约 **151,186** 条规则。带 `全量` 的为 `_All` 全量版（域名最全，Apple 必须用全量版，主规则里没有域名；同目录下的 `<Cat>.list` 为轻量版）。链接均为 raw 直链，点开即用，也可直接复制。

## 暂未收录的全量版（18 个）

以下为上游的 `_All` 全量版（域名最全），因单个文件过大暂未镜像；需要时可按需补充。链接为上游原库地址（已归档，不会再变）：

| 规则 | 大小 | 上游链接 |
| --- | ---: | --- |
| AdvertisingTest | 9.90 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/AdvertisingTest/AdvertisingTest_All.list` |
| Advertising | 9.16 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Advertising/Advertising_All.list` |
| AdGuardSDNSFilter | 3.54 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/AdGuardSDNSFilter/AdGuardSDNSFilter_All.list` |
| ChinaMax | 3.11 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/ChinaMax/ChinaMax_All.list` |
| ChinaMaxNoMedia | 3.10 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia_All.list` |
| ChinaMaxNoIP | 2.80 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP_All.list` |
| ChinaTest | 2.79 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/ChinaTest/ChinaTest_All.list` |
| EasyPrivacy | 1.38 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/EasyPrivacy/EasyPrivacy_All.list` |
| Privacy | 1.38 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Privacy/Privacy_All.list` |
| Global | 0.97 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Global/Global_All.list` |
| AdvertisingLite | 0.91 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/AdvertisingLite/AdvertisingLite_All.list` |
| Proxy | 0.18 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Proxy/Proxy_All.list` |
| China | 0.10 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/China/China_All.list` |
| ChinaNoMedia | 0.09 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/ChinaNoMedia/ChinaNoMedia_All.list` |
| IPTVOther | 0.08 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/IPTVOther/IPTVOther_All.list` |
| Tencent | 0.07 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Tencent/Tencent_All.list` |
| GlobalMedia | 0.06 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/GlobalMedia/GlobalMedia_All.list` |
| Alibaba | 0.04 MB | `https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Surge/Alibaba/Alibaba_All.list` |

## 基础分流（65 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| ChinaIPsTest  | 23,024 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaIPs/ChinaIPsTest/ChinaIPsTest.list` |
| ChinaIPs  | 19,619 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaIPs/ChinaIPs.list` |
| ChinaIPsTest_No_IPv6  | 16,177 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaIPs/ChinaIPsTest/ChinaIPsTest_No_IPv6.list` |
| ChinaIPs_No_IPv6  | 13,947 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaIPs/ChinaIPs_No_IPv6.list` |
| ChinaMax  | 12,698 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMax/ChinaMax.list` |
| ChinaMaxNoMedia  | 12,692 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMaxNoMedia/ChinaMaxNoMedia.list` |
| ChinaMax_No_IPv6  | 8,386 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMax/ChinaMax_No_IPv6.list` |
| ChinaIPsBGP  | 3,916 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaIPsBGP/ChinaIPsBGP.list` |
| CloudGlobal  | 2,861 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/CloudGlobal/CloudGlobal.list` |
| AmazonCloud  | 1,952 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/AmazonCloud/AmazonCloud.list` |
| GlobalMedia  | 1,024 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GlobalMedia/GlobalMedia.list` |
| ChinaASN  | 1,009 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaASN/ChinaASN.list` |
| ProxyLite  | 1,004 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ProxyLite/ProxyLite.list` |
| ChinaMedia  | 446 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMedia/ChinaMedia.list` |
| STUN  | 366 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/STUN/STUN.list` |
| AkamaiCloud  | 275 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/AkamaiCloud/AkamaiCloud.list` |
| Direct  | 268 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Direct/Direct.list` |
| CloudCN  | 231 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/CloudCN/CloudCN.list` |
| Global  | 202 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Global/Global.list` |
| WangSuKeJi  | 189 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WangSuKeJi/WangSuKeJi.list` |
| Direct  | 149 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdGuardSDNSFilter/Direct/Direct.list` |
| Lan  | 142 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Lan/Lan.list` |
| ChinaMaxNoIP  | 137 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMaxNoIP/ChinaMaxNoIP.list` |
| Proxy  | 134 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Proxy/Proxy.list` |
| DNS  | 119 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DNS/DNS.list` |
| ChinaTest  | 106 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaTest/ChinaTest.list` |
| TencentCloud  | 104 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/TencentCloud/TencentCloud.list` |
| ChinaTelecom  | 83 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaTelecom/ChinaTelecom.list` |
| NTPService  | 82 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NTPService/NTPService.list` |
| SystemOTA  | 78 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SystemOTA/SystemOTA.list` |
| HiNet  | 65 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/HiNet/HiNet.list` |
| Cloudflare  | 65 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloudflare/Cloudflare.list` |
| BlockHttpDNS  | 63 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BlockHttpDNS/BlockHttpDNS.list` |
| China  | 63 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/China/China.list` |
| iCloud  | 61 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iCloud/iCloud.list` |
| BaiShanYunKeJi  | 59 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BaiShanYunKeJi/BaiShanYunKeJi.list` |
| ChinaNoMedia  | 57 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaNoMedia/ChinaNoMedia.list` |
| QiNiuYun  | 53 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/QiNiuYun/QiNiuYun.list` |
| NaSDDNS  | 46 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NaSDDNS/NaSDDNS.list` |
| AppleProxy  | 45 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleProxy/AppleProxy.list` |
| ChinaMobile  | 38 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaMobile/ChinaMobile.list` |
| BaiduCloud  | 38 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/BaiduCloud/BaiduCloud.list` |
| UCloud  | 37 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UCloud/UCloud.list` |
| ChinaUnicom  | 34 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaUnicom/ChinaUnicom.list` |
| HuaweiCloud  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/HuaweiCloud/HuaweiCloud.list` |
| NeteaseCloud  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/NeteaseCloud/NeteaseCloud.list` |
| DtDNS  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DtDNS/DtDNS.list` |
| GovCN  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GovCN/GovCN.list` |
| UPYun  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UPYun/UPYun.list` |
| Cloudflarecn  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloudflarecn/Cloudflarecn.list` |
| DiLianWangLuo  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DiLianWangLuo/DiLianWangLuo.list` |
| GlobalSign  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GlobalSign/GlobalSign.list` |
| KingsoftCloud  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/KingsoftCloud/KingsoftCloud.list` |
| QingCloud  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/QingCloud/QingCloud.list` |
| ZDNS  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZDNS/ZDNS.list` |
| ParamountPlus  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ParamountPlus/ParamountPlus.list` |
| 360Cloud  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/360Cloud/360Cloud.list` |
| JingDongCloud  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cloud/JingDongCloud/JingDongCloud.list` |
| DynDNS  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DynDNS/DynDNS.list` |
| Limelight  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Limelight/Limelight.list` |
| Akamai  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Akamai/Akamai.list` |
| ChinaDNS  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaDNS/ChinaDNS.list` |
| SoundCloud  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SoundCloud/SoundCloud.list` |
| Maocloud  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Maocloud/Maocloud.list` |
| AirChina  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AirChina/AirChina.list` |

## Apple 全家（17 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Apple 全量 | 1,615 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Apple/Apple_All.list` |
| AppleHardware  | 226 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleHardware/AppleHardware.list` |
| AppleFirmware  | 175 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleFirmware/AppleFirmware.list` |
| AppleMedia  | 52 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleMedia/AppleMedia.list` |
| AppleDev  | 40 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleDev/AppleDev.list` |
| AppleDaily  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleDaily/AppleDaily.list` |
| AppleMusic  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleMusic/AppleMusic.list` |
| AppleTV  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleTV/AppleTV.list` |
| iCloudPrivateRelay  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iCloudPrivateRelay/iCloudPrivateRelay.list` |
| AppleID  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleID/AppleID.list` |
| FindMy  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FindMy/FindMy.list` |
| TestFlight  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TestFlight/TestFlight.list` |
| AppStore  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppStore/AppStore.list` |
| AppleMail  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleMail/AppleMail.list` |
| AppleNews  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppleNews/AppleNews.list` |
| FitnessPlus  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FitnessPlus/FitnessPlus.list` |
| Siri  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Siri/Siri.list` |

## AI（8 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Copilot  | 51 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Copilot/Copilot.list` |
| OpenAI  | 35 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OpenAI/OpenAI.list` |
| Gemini  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gemini/Gemini.list` |
| BardAI  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BardAI/BardAI.list` |
| Anthropic  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Anthropic/Anthropic.list` |
| Claude  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Claude/Claude.list` |
| aiXcoder  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/aiXcoder/aiXcoder.list` |
| Civitai  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Civitai/Civitai.list` |

## 广告隐私（18 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| AdvertisingTest  | 806 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdvertisingTest/AdvertisingTest.list` |
| Advertising  | 782 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Advertising/Advertising.list` |
| AdvertisingLite  | 377 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdvertisingLite/AdvertisingLite.list` |
| Hijacking  | 228 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hijacking/Hijacking.list` |
| AdvertisingMiTV  | 165 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdvertisingMiTV/AdvertisingMiTV.list` |
| Marketing  | 56 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Marketing/Marketing.list` |
| MIUIPrivacy  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MIUIPrivacy/MIUIPrivacy.list` |
| Domob  | 26 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Domob/Domob.list` |
| Privacy  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Privacy/Privacy.list` |
| ZhihuAds  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhihuAds/ZhihuAds.list` |
| Addthis  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Addthis/Addthis.list` |
| AppLovin  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AppLovin/AppLovin.list` |
| AddToAny  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AddToAny/AddToAny.list` |
| AdColony  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdColony/AdColony.list` |
| Flurry  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Flurry/Flurry.list` |
| Pubmatic  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pubmatic/Pubmatic.list` |
| Sharethis  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sharethis/Sharethis.list` |
| Threads  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Threads/Threads.list` |

## 流媒体视频（75 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| IPTVMainland  | 2,297 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/IPTVMainland/IPTVMainland.list` |
| Netflix  | 1,158 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Netflix/Netflix.list` |
| KuaiShou  | 678 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KuaiShou/KuaiShou.list` |
| IPTVOther  | 515 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/IPTVOther/IPTVOther.list` |
| YouTube  | 190 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YouTube/YouTube.list` |
| Disney  | 175 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Disney/Disney.list` |
| BiliBili  | 133 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BiliBili/BiliBili.list` |
| CIBN  | 71 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CIBN/CIBN.list` |
| iQIYI  | 63 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iQIYI/iQIYI.list` |
| Hulu  | 59 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hulu/Hulu.list` |
| HuluUSA  | 53 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HuluUSA/HuluUSA.list` |
| Emby  | 52 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Emby/Emby.list` |
| TencentVideo  | 51 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TencentVideo/TencentVideo.list` |
| HBO  | 50 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HBO/HBO.list` |
| Youku  | 37 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Youku/Youku.list` |
| TikTok  | 36 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TikTok/TikTok.list` |
| WanKaHuanJu  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WanKaHuanJu/WanKaHuanJu.list` |
| AmazonPrimeVideo  | 28 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AmazonPrimeVideo/AmazonPrimeVideo.list` |
| AbemaTV  | 24 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AbemaTV/AbemaTV.list` |
| HBOHK  | 24 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HBOHK/HBOHK.list` |
| TVB  | 23 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TVB/TVB.list` |
| Twitch  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Twitch/Twitch.list` |
| iQIYIIntl  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iQIYIIntl/iQIYIIntl.list` |
| Abema  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Abema/Abema.list` |
| DMM  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DMM/DMM.list` |
| HBOAsia  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HBOAsia/HBOAsia.list` |
| HuanJu  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HuanJu/HuanJu.list` |
| DAZN  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DAZN/DAZN.list` |
| PPTV  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PPTV/PPTV.list` |
| PrimeVideo  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PrimeVideo/PrimeVideo.list` |
| DiscoveryPlus  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DiscoveryPlus/DiscoveryPlus.list` |
| Vimeo  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Vimeo/Vimeo.list` |
| Anime  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Anime/Anime.list` |
| DouYin  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DouYin/DouYin.list` |
| Douyu  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Douyu/Douyu.list` |
| LeTV  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LeTV/LeTV.list` |
| HBOUSA  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HBOUSA/HBOUSA.list` |
| ViuTV  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ViuTV/ViuTV.list` |
| Espn  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Espn/Espn.list` |
| Funshion  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Funshion/Funshion.list` |
| LineTV  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LineTV/LineTV.list` |
| Niconico  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Niconico/Niconico.list` |
| WeTV  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WeTV/WeTV.list` |
| ZeeTV  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZeeTV/ZeeTV.list` |
| HunanTV  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HunanTV/HunanTV.list` |
| NivodTV  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NivodTV/NivodTV.list` |
| Viki  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Viki/Viki.list` |
| BesTV  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BesTV/BesTV.list` |
| TVer  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TVer/TVer.list` |
| myTVSUPER  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/myTVSUPER/myTVSUPER.list` |
| ATTWatchTV  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ATTWatchTV/ATTWatchTV.list` |
| EncoreTVB  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/EncoreTVB/EncoreTVB.list` |
| HuaShuTV  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HuaShuTV/HuaShuTV.list` |
| KKTV  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KKTV/KKTV.list` |
| Dailymotion  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dailymotion/Dailymotion.list` |
| HuluJP  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HuluJP/HuluJP.list` |
| Sling  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sling/Sling.list` |
| YouTubeMusic  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YouTubeMusic/YouTubeMusic.list` |
| HamiVideo  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HamiVideo/HamiVideo.list` |
| HuYa  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HuYa/HuYa.list` |
| ITV  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ITV/ITV.list` |
| My5  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/My5/My5.list` |
| CETV  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CETV/CETV.list` |
| HWTV  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HWTV/HWTV.list` |
| NaverTV  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NaverTV/NaverTV.list` |
| BiliBiliIntl  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BiliBiliIntl/BiliBiliIntl.list` |
| CableTV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CableTV/CableTV.list` |
| FuboTV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FuboTV/FuboTV.list` |
| HKOpenTV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HKOpenTV/HKOpenTV.list` |
| LiTV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LiTV/LiTV.list` |
| Peacock  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Peacock/Peacock.list` |
| PandoraTV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PandoraTV/PandoraTV.list` |
| Kantv  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Kantv/Kantv.list` |
| MeWatch  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MeWatch/MeWatch.list` |
| VidolTV  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VidolTV/VidolTV.list` |

## 音乐音频（19 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| NetEase  | 146 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NetEase/NetEase.list` |
| KugouKuwo  | 109 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KugouKuwo/KugouKuwo.list` |
| Qobuz  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Qobuz/Qobuz.list` |
| LastFM  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LastFM/LastFM.list` |
| Spotify  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Spotify/Spotify.list` |
| NetEaseMusic  | 30 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NetEaseMusic/NetEaseMusic.list` |
| Himalaya  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Himalaya/Himalaya.list` |
| Ku6  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Ku6/Ku6.list` |
| JOOX  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JOOX/JOOX.list` |
| KKBOX  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KKBOX/KKBOX.list` |
| TaiheMusic  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TaiheMusic/TaiheMusic.list` |
| TIDAL  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TIDAL/TIDAL.list` |
| Migu  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Migu/Migu.list` |
| XiamiMusic  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XiamiMusic/XiamiMusic.list` |
| Deezer  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Deezer/Deezer.list` |
| HibyMusic  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HibyMusic/HibyMusic.list` |
| KuKeMusic  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KuKeMusic/KuKeMusic.list` |
| MOOV  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MOOV/MOOV.list` |
| MOOMusic  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MOOMusic/MOOMusic.list` |

## 社交通讯（31 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Facebook  | 570 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Facebook/Facebook.list` |
| WeChat  | 332 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WeChat/WeChat.list` |
| Telegram  | 46 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Telegram/Telegram.list` |
| Blued  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Blued/Blued.list` |
| Twitter  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Twitter/Twitter.list` |
| BaiDuTieBa  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BaiDuTieBa/BaiDuTieBa.list` |
| Discord  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Discord/Discord.list` |
| Line  | 24 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Line/Line.list` |
| Pinterest  | 23 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pinterest/Pinterest.list` |
| Whatsapp  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Whatsapp/Whatsapp.list` |
| KakaoTalk  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KakaoTalk/KakaoTalk.list` |
| TianYaForum  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TianYaForum/TianYaForum.list` |
| Hupu  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hupu/Hupu.list` |
| Majsoul  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Majsoul/Majsoul.list` |
| Reddit  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Reddit/Reddit.list` |
| VK  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VK/VK.list` |
| Zhihu  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Zhihu/Zhihu.list` |
| Snap  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Snap/Snap.list` |
| JianShu  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JianShu/JianShu.list` |
| TelegramNL  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TelegramNL/TelegramNL.list` |
| FanFou  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FanFou/FanFou.list` |
| Instagram  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Instagram/Instagram.list` |
| MOMOShop  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MOMOShop/MOMOShop.list` |
| Weibo  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Weibo/Weibo.list` |
| XiaoHongShu  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XiaoHongShu/XiaoHongShu.list` |
| DouBan  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DouBan/DouBan.list` |
| PotatoChat  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PotatoChat/PotatoChat.list` |
| TelegramSG  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TelegramSG/TelegramSG.list` |
| Tumblr  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Tumblr/Tumblr.list` |
| TelegramUS  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TelegramUS/TelegramUS.list` |
| Zalo  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Zalo/Zalo.list` |

## 游戏（53 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Beats  | 714 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Beats/Beats.list` |
| Game  | 612 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/Game.list` |
| EA  | 165 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/EA/EA.list` |
| Nintendo  | 126 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Nintendo/Nintendo.list` |
| AdobeActivation  | 118 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AdobeActivation/AdobeActivation.list` |
| IKEA  | 95 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/IKEA/IKEA.list` |
| Steam  | 69 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Steam/Steam.list` |
| Blizzard  | 62 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Blizzard/Blizzard.list` |
| Riot  | 55 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Riot/Riot.list` |
| Xbox  | 42 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Xbox/Xbox.list` |
| GameDownload  | 39 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/GameDownload/GameDownload.list` |
| NGAA  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NGAA/NGAA.list` |
| DuoWan  | 27 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DuoWan/DuoWan.list` |
| PingAn  | 27 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PingAn/PingAn.list` |
| Supercell  | 24 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Supercell/Supercell.list` |
| SteamCN  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SteamCN/SteamCN.list` |
| Assassin'sCreed-Origins  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Assassin'sCreed/Assassin'sCreed-Origins/Assassin'sCreed-Origins.list` |
| Assassin'sCreed-Origins  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/Assassin'sCreed-Origins/Assassin'sCreed-Origins.list` |
| GameDownloadCN  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/GameDownloadCN/GameDownloadCN.list` |
| Epic  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Epic/Epic.list` |
| Garena  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Garena/Garena.list` |
| 4399  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/4399/4399.list` |
| LianMeng  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LianMeng/LianMeng.list` |
| HoYoverse  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HoYoverse/HoYoverse.list` |
| WanMeiShiJie  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WanMeiShiJie/WanMeiShiJie.list` |
| Teambition  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Teambition/Teambition.list` |
| HeroesoftheStorm  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HeroesoftheStorm/HeroesoftheStorm.list` |
| Bahamut  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Bahamut/Bahamut.list` |
| StarCraftII  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/StarCraftII/StarCraftII.list` |
| TeamViewer  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TeamViewer/TeamViewer.list` |
| WorldofWarcraft  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WorldofWarcraft/WorldofWarcraft.list` |
| DiabloIII  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DiabloIII/DiabloIII.list` |
| Nikke  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/Nikke/Nikke.list` |
| Origin  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Origin/Origin.list` |
| Overwatch  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Overwatch/Overwatch.list` |
| Rockstar  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Rockstar/Rockstar.list` |
| UBI  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UBI/UBI.list` |
| 2KGames  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/2KGames/2KGames.list` |
| DigitalOcean  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DigitalOcean/DigitalOcean.list` |
| Gog  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gog/Gog.list` |
| Hearthstone  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hearthstone/Hearthstone.list` |
| NGA  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NGA/NGA.list` |
| PlayStation  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PlayStation/PlayStation.list` |
| Roblox  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/Roblox/Roblox.list` |
| TencentLoLMobile  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/TencentLoLMobile/TencentLoLMobile.list` |
| Nikkei  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Nikkei/Nikkei.list` |
| WildRift  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WildRift/WildRift.list` |
| LondonReal  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LondonReal/LondonReal.list` |
| Reabble  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Reabble/Reabble.list` |
| TapTap  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TapTap/TapTap.list` |
| Accuweather  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Accuweather/Accuweather.list` |
| Ubisoft  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Ubisoft/Ubisoft.list` |
| Wteam  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Wteam/Wteam.list` |

## 出行旅游（9 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| 58TongCheng  | 61 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/58TongCheng/58TongCheng.list` |
| XieCheng  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XieCheng/XieCheng.list` |
| DiDi  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DiDi/DiDi.list` |
| FeiZhu  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FeiZhu/FeiZhu.list` |
| 12306  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/12306/12306.list` |
| GaoDe  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GaoDe/GaoDe.list` |
| TongCheng  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TongCheng/TongCheng.list` |
| HaiNanHangKong  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HaiNanHangKong/HaiNanHangKong.list` |
| Stripe  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Stripe/Stripe.list` |

## 购物生活（24 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| AmazonIP  | 1,521 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AmazonIP/AmazonIP.list` |
| JingDong  | 249 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JingDong/JingDong.list` |
| Amazon  | 206 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Amazon/Amazon.list` |
| AmazonCN  | 47 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AmazonCN/AmazonCN.list` |
| eBay  | 44 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/eBay/eBay.list` |
| Starbucks  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Starbucks/Starbucks.list` |
| SuNing  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SuNing/SuNing.list` |
| McDonalds  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/McDonalds/McDonalds.list` |
| Shopee  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Shopee/Shopee.list` |
| SFExpress  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SFExpress/SFExpress.list` |
| XianYu  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XianYu/XianYu.list` |
| Eleme  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Eleme/Eleme.list` |
| HeMa  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HeMa/HeMa.list` |
| Mogujie  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Mogujie/Mogujie.list` |
| CaiNiao  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CaiNiao/CaiNiao.list` |
| SMZDM  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SMZDM/SMZDM.list` |
| MeiTuan  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MeiTuan/MeiTuan.list` |
| KuaiDi100  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KuaiDi100/KuaiDi100.list` |
| VipShop  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VipShop/VipShop.list` |
| ZhuanZhuan  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhuanZhuan/ZhuanZhuan.list` |
| AmazonTrust  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AmazonTrust/AmazonTrust.list` |
| Pinduoduo  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pinduoduo/Pinduoduo.list` |
| YouZan  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YouZan/YouZan.list` |
| DangDang  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DangDang/DangDang.list` |

## 开发办公（51 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Google  | 703 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Google/Google.list` |
| Microsoft  | 673 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Microsoft/Microsoft.list` |
| Baidu  | 251 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Baidu/Baidu.list` |
| Developer  | 70 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Developer/Developer.list` |
| Naver  | 61 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Naver/Naver.list` |
| Ubuntu  | 54 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Ubuntu/Ubuntu.list` |
| Yandex  | 52 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Yandex/Yandex.list` |
| Duckduckgo  | 43 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Duckduckgo/Duckduckgo.list` |
| GoogleFCM  | 41 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GoogleFCM/GoogleFCM.list` |
| GitHub  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GitHub/GitHub.list` |
| Vercel  | 27 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Vercel/Vercel.list` |
| Oracle  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Oracle/Oracle.list` |
| CSDN  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CSDN/CSDN.list` |
| Opera  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Opera/Opera.list` |
| Mozilla  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Mozilla/Mozilla.list` |
| Stackexchange  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Stackexchange/Stackexchange.list` |
| 51Job  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/51Job/51Job.list` |
| JiGuangTuiSong  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JiGuangTuiSong/JiGuangTuiSong.list` |
| OneDrive  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OneDrive/OneDrive.list` |
| GoogleEarth  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GoogleEarth/GoogleEarth.list` |
| Jetbrains  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Jetbrains/Jetbrains.list` |
| Salesforce  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Salesforce/Salesforce.list` |
| ShenMa  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ShenMa/ShenMa.list` |
| JueJin  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JueJin/JueJin.list` |
| Mail  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Mail/Mail.list` |
| DingTalk  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DingTalk/DingTalk.list` |
| Slack  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Slack/Slack.list` |
| Bing  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Bing/Bing.list` |
| GoogleDrive  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GoogleDrive/GoogleDrive.list` |
| Shopify  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Shopify/Shopify.list` |
| Wordpress  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Wordpress/Wordpress.list` |
| Docker  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Docker/Docker.list` |
| GitLab  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GitLab/GitLab.list` |
| Notion  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Notion/Notion.list` |
| Python  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Python/Python.list` |
| Atlassian  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Atlassian/Atlassian.list` |
| Protonmail  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Protonmail/Protonmail.list` |
| Anaconda  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Anaconda/Anaconda.list` |
| MicrosoftEdge  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MicrosoftEdge/MicrosoftEdge.list` |
| SourceForge  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SourceForge/SourceForge.list` |
| Teams  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Teams/Teams.list` |
| GitBook  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GitBook/GitBook.list` |
| Jfrog  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Jfrog/Jfrog.list` |
| Mailru  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Mailru/Mailru.list` |
| Npmjs  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Npmjs/Npmjs.list` |
| Apifox  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Apifox/Apifox.list` |
| Gitee  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gitee/Gitee.list` |
| Figma  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Figma/Figma.list` |
| GoogleSearch  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GoogleSearch/GoogleSearch.list` |
| GoogleVoice  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GoogleVoice/GoogleVoice.list` |
| Linux  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Linux/Linux.list` |

## 新闻媒体（21 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Sina  | 108 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sina/Sina.list` |
| Sohu  | 53 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sohu/Sohu.list` |
| VOA  | 51 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VOA/VOA.list` |
| CCTV  | 37 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CCTV/CCTV.list` |
| CNNIC  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CNNIC/CNNIC.list` |
| ThomsonReuters  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ThomsonReuters/ThomsonReuters.list` |
| BBC  | 29 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BBC/BBC.list` |
| CaiXinChuanMei  | 24 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CaiXinChuanMei/CaiXinChuanMei.list` |
| Bloomberg  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Bloomberg/Bloomberg.list` |
| Huffpost  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Huffpost/Huffpost.list` |
| Dailymail  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dailymail/Dailymail.list` |
| NYTimes  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NYTimes/NYTimes.list` |
| 9News  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/9News/9News.list` |
| RTHK  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/RTHK/RTHK.list` |
| FengHuangWang  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FengHuangWang/FengHuangWang.list` |
| ALJazeera  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ALJazeera/ALJazeera.list` |
| Asahi  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Asahi/Asahi.list` |
| CNN  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CNN/CNN.list` |
| ChinaNews  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChinaNews/ChinaNews.list` |
| NYPost  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NYPost/NYPost.list` |
| AFP  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AFP/AFP.list` |

## 金融银行（19 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| PayPal  | 248 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PayPal/PayPal.list` |
| Crypto  | 201 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Crypto/Crypto.list` |
| VISA  | 99 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VISA/VISA.list` |
| ICBC  | 58 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ICBC/ICBC.list` |
| Cryptocurrency  | 43 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cryptocurrency/Cryptocurrency.list` |
| CMB  | 38 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CMB/CMB.list` |
| EastMoney  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/EastMoney/EastMoney.list` |
| BOC  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BOC/BOC.list` |
| AliPay  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AliPay/AliPay.list` |
| TigerFintech  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TigerFintech/TigerFintech.list` |
| CCB  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CCB/CCB.list` |
| UnionPay  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UnionPay/UnionPay.list` |
| CEB  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CEB/CEB.list` |
| Binance  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Binance/Binance.list` |
| XueQiu  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XueQiu/XueQiu.list` |
| BOCOM  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BOCOM/BOCOM.list` |
| CGB  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CGB/CGB.list` |
| OKX  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OKX/OKX.list` |
| PSBC  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PSBC/PSBC.list` |

## 硬件厂商（34 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| BMW  | 729 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BMW/BMW.list` |
| Intel  | 261 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Intel/Intel.list` |
| Fox  | 257 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Fox/Fox.list` |
| Kingsoft  | 256 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Kingsoft/Kingsoft.list` |
| Verizon  | 183 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Verizon/Verizon.list` |
| Huawei  | 160 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Huawei/Huawei.list` |
| XiaoMi  | 158 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XiaoMi/XiaoMi.list` |
| iFlytek  | 151 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iFlytek/iFlytek.list` |
| Adobe  | 137 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Adobe/Adobe.list` |
| Cisco  | 118 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cisco/Cisco.list` |
| Dell  | 118 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dell/Dell.list` |
| Sony  | 116 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sony/Sony.list` |
| Canon  | 70 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Canon/Canon.list` |
| Nvidia  | 62 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Nvidia/Nvidia.list` |
| OPPO  | 56 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OPPO/OPPO.list` |
| Geely  | 50 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Geely/Geely.list` |
| Qualcomm  | 45 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Qualcomm/Qualcomm.list` |
| LG  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LG/LG.list` |
| Lenovo  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Lenovo/Lenovo.list` |
| Adidas  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Adidas/Adidas.list` |
| MeiZu  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MeiZu/MeiZu.list` |
| Vivo  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Vivo/Vivo.list` |
| Samsung  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Samsung/Samsung.list` |
| Nike  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Nike/Nike.list` |
| Logitech  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Logitech/Logitech.list` |
| FOXPlus  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FOXPlus/FOXPlus.list` |
| Gigabyte  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gigabyte/Gigabyte.list` |
| OnePlus  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OnePlus/OnePlus.list` |
| TCL  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TCL/TCL.list` |
| Acer  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Acer/Acer.list` |
| Hpplay  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hpplay/Hpplay.list` |
| FOXNOW  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FOXNOW/FOXNOW.list` |
| HP  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HP/HP.list` |
| Razer  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Razer/Razer.list` |

## 教育学习（14 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| Scholar  | 231 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Scholar/Scholar.list` |
| GlobalScholar  | 230 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GlobalScholar/GlobalScholar.list` |
| YuanFuDao  | 86 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YuanFuDao/YuanFuDao.list` |
| 17zuoye  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/17zuoye/17zuoye.list` |
| ZhangYue  | 26 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhangYue/ZhangYue.list` |
| Wikimedia  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Wikimedia/Wikimedia.list` |
| CNKI  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CNKI/CNKI.list` |
| DingXiangYuan  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DingXiangYuan/DingXiangYuan.list` |
| Wikipedia  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Wikipedia/Wikipedia.list` |
| XueErSi  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XueErSi/XueErSi.list` |
| Duolingo  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Duolingo/Duolingo.list` |
| FreeCodeCamp  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FreeCodeCamp/FreeCodeCamp.list` |
| Udacity  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Udacity/Udacity.list` |
| W3schools  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/W3schools/W3schools.list` |

## 工具效率（17 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| PrivateTracker  | 248 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PrivateTracker/PrivateTracker.list` |
| UC  | 38 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UC/UC.list` |
| LanZouYun  | 36 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LanZouYun/LanZouYun.list` |
| Xunlei  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Xunlei/Xunlei.list` |
| YunFanJiaSu  | 32 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YunFanJiaSu/YunFanJiaSu.list` |
| Rarbg  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Rarbg/Rarbg.list` |
| Download  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Download/Download.list` |
| Synology  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Synology/Synology.list` |
| Dropbox  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dropbox/Dropbox.list` |
| Speedtest  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Speedtest/Speedtest.list` |
| ZhiYunZhong  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhiYunZhong/ZhiYunZhong.list` |
| Gucci  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gucci/Gucci.list` |
| JianGuoYun  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JianGuoYun/JianGuoYun.list` |
| ChengTongWangPan  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChengTongWangPan/ChengTongWangPan.list` |
| WeiZhiYunDong  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WeiZhiYunDong/WeiZhiYunDong.list` |
| Pandora  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pandora/Pandora.list` |
| Chromecast  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Chromecast/Chromecast.list` |

## 其他服务（216 类）

| 规则 | 条数 | 链接 |
| --- | ---: | --- |
| ByteDance  | 373 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ByteDance/ByteDance.list` |
| 360  | 259 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/360/360.list` |
| USMedia  | 101 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/USMedia/USMedia.list` |
| BianFeng  | 100 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BianFeng/BianFeng.list` |
| ClubhouseIP  | 88 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ClubhouseIP/ClubhouseIP.list` |
| Bestbuy  | 82 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Bestbuy/Bestbuy.list` |
| WiFiMaster  | 62 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WiFiMaster/WiFiMaster.list` |
| Alibaba  | 58 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Alibaba/Alibaba.list` |
| 17173  | 57 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/17173/17173.list` |
| CAS  | 43 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CAS/CAS.list` |
| AirWick  | 40 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AirWick/AirWick.list` |
| ChunYou  | 40 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChunYou/ChunYou.list` |
| TaiKang  | 38 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TaiKang/TaiKang.list` |
| CBS  | 37 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CBS/CBS.list` |
| ifanr  | 34 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ifanr/ifanr.list` |
| ShiJiChaoXing  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ShiJiChaoXing/ShiJiChaoXing.list` |
| UKMedia  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/UKMedia/UKMedia.list` |
| Verisign  | 33 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Verisign/Verisign.list` |
| AsianMedia  | 31 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AsianMedia/AsianMedia.list` |
| WangXinKeJi  | 26 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WangXinKeJi/WangXinKeJi.list` |
| Gettyimages  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Gettyimages/Gettyimages.list` |
| KuangShi  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KuangShi/KuangShi.list` |
| PCCW  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PCCW/PCCW.list` |
| Tencent  | 25 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Tencent/Tencent.list` |
| TianWeiChengXin  | 23 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TianWeiChengXin/TianWeiChengXin.list` |
| Westerndigital  | 23 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Westerndigital/Westerndigital.list` |
| 178  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/178/178.list` |
| KouDaiShiShang  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KouDaiShiShang/KouDaiShiShang.list` |
| NBC  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NBC/NBC.list` |
| RuanMei  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/RuanMei/RuanMei.list` |
| Zee  | 22 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Zee/Zee.list` |
| YYeTs  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YYeTs/YYeTs.list` |
| YouMengChuangXiang  | 21 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YouMengChuangXiang/YouMengChuangXiang.list` |
| LeJu  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LeJu/LeJu.list` |
| ZhongXingTongXun  | 20 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhongXingTongXun/ZhongXingTongXun.list` |
| 6JianFang  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/6JianFang/6JianFang.list` |
| FangZhengDianZi  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FangZhengDianZi/FangZhengDianZi.list` |
| XingKongWuXian  | 19 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XingKongWuXian/XingKongWuXian.list` |
| Faronics  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Faronics/Faronics.list` |
| MingLueZhaoHui  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MingLueZhaoHui/MingLueZhaoHui.list` |
| Rakuten  | 18 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Rakuten/Rakuten.list` |
| LuDaShi  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LuDaShi/LuDaShi.list` |
| XiaoGouKeJi  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XiaoGouKeJi/XiaoGouKeJi.list` |
| ZhiYinManKe  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhiYinManKe/ZhiYinManKe.list` |
| ZhongWeiShiJi  | 17 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhongWeiShiJi/ZhongWeiShiJi.list` |
| SkyGO  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SkyGO/SkyGO.list` |
| Voxmedia  | 16 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Voxmedia/Voxmedia.list` |
| Assassin'sCreed-Odyssey  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Assassin'sCreed/Assassin'sCreed-Odyssey/Assassin'sCreed-Odyssey.list` |
| Assassin'sCreed-Odyssey  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Game/Assassin'sCreed-Odyssey/Assassin'sCreed-Odyssey.list` |
| SmarTone  | 15 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SmarTone/SmarTone.list` |
| BrightCove  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BrightCove/BrightCove.list` |
| DigiCert  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DigiCert/DigiCert.list` |
| MEGA  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MEGA/MEGA.list` |
| SuiShiChuanMei  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SuiShiChuanMei/SuiShiChuanMei.list` |
| YiXiaKeJi  | 14 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YiXiaKeJi/YiXiaKeJi.list` |
| CKJR  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CKJR/CKJR.list` |
| Zoho  | 13 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Zoho/Zoho.list` |
| Heroku  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Heroku/Heroku.list` |
| IBM  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/IBM/IBM.list` |
| LinkedIn  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LinkedIn/LinkedIn.list` |
| Manorama  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Manorama/Manorama.list` |
| Tesla  | 12 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Tesla/Tesla.list` |
| AnTianKeJi  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AnTianKeJi/AnTianKeJi.list` |
| DaMai  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DaMai/DaMai.list` |
| GuiGuDongLi  | 11 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/GuiGuDongLi/GuiGuDongLi.list` |
| 115  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/115/115.list` |
| 1337x  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/1337x/1337x.list` |
| 56  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/56/56.list` |
| BaiFenDian  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BaiFenDian/BaiFenDian.list` |
| Japonx  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Japonx/Japonx.list` |
| Picacg  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Picacg/Picacg.list` |
| SouFang  | 10 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SouFang/SouFang.list` |
| HanYi  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HanYi/HanYi.list` |
| OuPeng  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OuPeng/OuPeng.list` |
| Pixnet  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pixnet/Pixnet.list` |
| Unity  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Unity/Unity.list` |
| WIX  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WIX/WIX.list` |
| ZhongYuanYiShang  | 9 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhongYuanYiShang/ZhongYuanYiShang.list` |
| BaoFengYingYin  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BaoFengYingYin/BaoFengYingYin.list` |
| Battle  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Battle/Battle.list` |
| BritboxUK  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BritboxUK/BritboxUK.list` |
| Camera360  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Camera360/Camera360.list` |
| Dedao  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dedao/Dedao.list` |
| DianCeWangKe  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DianCeWangKe/DianCeWangKe.list` |
| FengXiaWangLuo  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FengXiaWangLuo/FengXiaWangLuo.list` |
| HashiCorp  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HashiCorp/HashiCorp.list` |
| JinJiangWenXue  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/JinJiangWenXue/JinJiangWenXue.list` |
| Pixiv  | 8 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Pixiv/Pixiv.list` |
| 9to5  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/9to5/9to5.list` |
| Anjuke  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Anjuke/Anjuke.list` |
| CHT  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CHT/CHT.list` |
| CWSeed  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CWSeed/CWSeed.list` |
| Cake  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cake/Cake.list` |
| Deepin  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Deepin/Deepin.list` |
| DanDanZan  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DanDanZan/DanDanZan.list` |
| EHGallery  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/EHGallery/EHGallery.list` |
| Embl  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Embl/Embl.list` |
| Entrust  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Entrust/Entrust.list` |
| Movefree  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Movefree/Movefree.list` |
| Mojitianqi  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Mojitianqi/Mojitianqi.list` |
| PikPak  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PikPak/PikPak.list` |
| Sectigo  | 7 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Sectigo/Sectigo.list` |
| ABC  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ABC/ABC.list` |
| HKBN  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HKBN/HKBN.list` |
| LvMiLianChuang  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LvMiLianChuang/LvMiLianChuang.list` |
| Oreilly  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Oreilly/Oreilly.list` |
| Picsee  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Picsee/Picsee.list` |
| QuickConnect  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/QuickConnect/QuickConnect.list` |
| Zendesk  | 6 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Zendesk/Zendesk.list` |
| 8btc  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/8btc/8btc.list` |
| AMP  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AMP/AMP.list` |
| AcFun  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AcFun/AcFun.list` |
| Buypass  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Buypass/Buypass.list` |
| ChuangKeTie  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ChuangKeTie/ChuangKeTie.list` |
| Clubhouse  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Clubhouse/Clubhouse.list` |
| Comodo  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Comodo/Comodo.list` |
| Jwplayer  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Jwplayer/Jwplayer.list` |
| Keep  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Keep/Keep.list` |
| Olevod  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Olevod/Olevod.list` |
| PChome  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PChome/PChome.list` |
| PChomeTW  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PChomeTW/PChomeTW.list` |
| ShangHaiJuXiao  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ShangHaiJuXiao/ShangHaiJuXiao.list` |
| Spark  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Spark/Spark.list` |
| WoLai  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WoLai/WoLai.list` |
| XiaoYuanKeJi  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/XiaoYuanKeJi/XiaoYuanKeJi.list` |
| YiChe  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YiChe/YiChe.list` |
| YiZhiBo  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/YiZhiBo/YiZhiBo.list` |
| ZhongGuoShiHua  | 5 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ZhongGuoShiHua/ZhongGuoShiHua.list` |
| 36kr  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/36kr/36kr.list` |
| AMD  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AMD/AMD.list` |
| 6park  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/6park/6park.list` |
| AOL  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AOL/AOL.list` |
| Apkpure  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Apkpure/Apkpure.list` |
| Arphic  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Arphic/Arphic.list` |
| Classic  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Classic/Classic.list` |
| Collabora  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Collabora/Collabora.list` |
| DiSiFanShi  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/DiSiFanShi/DiSiFanShi.list` |
| Fiio  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Fiio/Fiio.list` |
| IMDB  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/IMDB/IMDB.list` |
| Intercom  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Intercom/Intercom.list` |
| KingSmith  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/KingSmith/KingSmith.list` |
| MeiTu  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MeiTu/MeiTu.list` |
| Patreon  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Patreon/Patreon.list` |
| SMG  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SMG/SMG.list` |
| SublimeText  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SublimeText/SublimeText.list` |
| TianTianKanKan  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TianTianKanKan/TianTianKanKan.list` |
| WenJuanXing  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WenJuanXing/WenJuanXing.list` |
| iTalkBB  | 4 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/iTalkBB/iTalkBB.list` |
| 4chan  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/4chan/4chan.list` |
| Aerogard  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Aerogard/Aerogard.list` |
| Agora  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Agora/Agora.list` |
| All4  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/All4/All4.list` |
| Atomdata  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Atomdata/Atomdata.list` |
| BeStore  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BeStore/BeStore.list` |
| Bootcss  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Bootcss/Bootcss.list` |
| Coolapk  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Coolapk/Coolapk.list` |
| Dandanplay  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dandanplay/Dandanplay.list` |
| Disqus  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Disqus/Disqus.list` |
| Dood  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dood/Dood.list` |
| Dynu  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dynu/Dynu.list` |
| Emojipedia  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Emojipedia/Emojipedia.list` |
| HKedcity  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/HKedcity/HKedcity.list` |
| Identrust  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Identrust/Identrust.list` |
| Jsdelivr  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Jsdelivr/Jsdelivr.list` |
| Jquery  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Jquery/Jquery.list` |
| LastPass  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LastPass/LastPass.list` |
| LivePerson  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/LivePerson/LivePerson.list` |
| MiWu  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/MiWu/MiWu.list` |
| Purikonejp  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Purikonejp/Purikonejp.list` |
| ShiNongZhiKe  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/ShiNongZhiKe/ShiNongZhiKe.list` |
| Scaleflex  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Scaleflex/Scaleflex.list` |
| SlideShare  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/SlideShare/SlideShare.list` |
| TaiWanGood  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TaiWanGood/TaiWanGood.list` |
| U17  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/U17/U17.list` |
| Vancl  | 3 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Vancl/Vancl.list` |
| Acplay  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Acplay/Acplay.list` |
| Actalis  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Actalis/Actalis.list` |
| Afdian  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Afdian/Afdian.list` |
| Anonv  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Anonv/Anonv.list` |
| BoXun  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/BoXun/BoXun.list` |
| Contentful  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Contentful/Contentful.list` |
| CyberTrust  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/CyberTrust/CyberTrust.list` |
| Dubox  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Dubox/Dubox.list` |
| FlipBoard  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/FlipBoard/FlipBoard.list` |
| Haveibeenpwned  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Haveibeenpwned/Haveibeenpwned.list` |
| Hkgolden  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Hkgolden/Hkgolden.list` |
| Imgur  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Imgur/Imgur.list` |
| Linguee  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Linguee/Linguee.list` |
| NowE  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/NowE/NowE.list` |
| OP  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/OP/OP.list` |
| Overcast  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Overcast/Overcast.list` |
| PBS  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/PBS/PBS.list` |
| Shanling  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Shanling/Shanling.list` |
| TeraBox  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TeraBox/TeraBox.list` |
| Tmdb  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Tmdb/Tmdb.list` |
| TruthSocial  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TruthSocial/TruthSocial.list` |
| VikACG  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/VikACG/VikACG.list` |
| Wanfang  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Wanfang/Wanfang.list` |
| friDay  | 2 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/friDay/friDay.list` |
| 4Paradigm  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/4Paradigm/4Paradigm.list` |
| 3dm  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/3dm/3dm.list` |
| 3Type  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/3Type/3Type.list` |
| 51nod  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/51nod/51nod.list` |
| APKCombo  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/APKCombo/APKCombo.list` |
| AiQiCha  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AiQiCha/AiQiCha.list` |
| Ali213  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Ali213/Ali213.list` |
| Android  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Android/Android.list` |
| Americasvoice  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Americasvoice/Americasvoice.list` |
| AnandTech  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/AnandTech/AnandTech.list` |
| Antutu  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Antutu/Antutu.list` |
| Cnet  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Cnet/Cnet.list` |
| Electron  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Electron/Electron.list` |
| Qyyjt  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/Qyyjt/Qyyjt.list` |
| TrustWave  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/TrustWave/TrustWave.list` |
| WeType  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/WeType/WeType.list` |
| zhanqi  | 1 | `https://raw.githubusercontent.com/Aswoth/Rules/main/rule/Surge/zhanqi/zhanqi.list` |
