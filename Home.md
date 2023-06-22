📍 定位服务
简介

保持模块启用,即可强制「定位服务」通过基于网络的地区检测结果始终为用户设置的地区，过程中无需关闭定位、走代理线路、更改国家地区语言等操作。
使用说明

地区检测结果的修改

触发一次基于网络的地区检测，即可改变检测结果
未装有SIM卡的iOS/iPadOS/macOS设备，可省略✈️飞行模式相关步骤
仅Wi-Fi模式/有线网络下可触发基于网络的定位检测
iPhone与移动蜂窝网络版ipad触发此检测需要预先开启✈️飞行模式，保持Wi-Fi链接，再触发检测 触发检查的方式:
启用[📍定位服务](safari-reader://github.com/VirgilClyne/iRingo/wiki/%F0%9F%93%8D-%E5%AE%9A%E4%BD%8D%E6%9C%8D%E5%8A%A1)模块（🇨🇳CN版除外，可辅以全局代理确保稳定）
开启✈️飞行模式
保持Wi-Fi或有线网络连接
重新打开地图应用、或开关定位服务（设置-隐私-定位服务）、或重新打开News等依赖地区检测的app
此时应在Loon的仪表-最近请求或Surge的工具-最近请求或Quantumult X的网络活动中观察到:
基于网络的地区检测的https://gspe1-ssl.ls.apple.com/pep/gcc链接
注:
验证模块生效方式：浏览器访问 https://gspe1-ssl.ls.apple.com/pep/gcc ，页面显示的两个字母即为当前修改的地区代码
触发成功会在中看到com.apple.geod进程对configuration.ls.apple.com, gspe1-ssl.ls.apple.com的连续访问
对于Wi-Fi版iPad与Mac，此检测方式为常规检测方式，无须开启✈️飞行模式
纯移动蜂窝网络下不触发此定位检测，将直接采用基于SIM卡的[移动设备网络代码](https://zh.wikipedia.org/wiki/%E7%A7%BB%E5%8A%A8%E8%AE%BE%E5%A4%87%E7%BD%91%E7%BB%9C%E4%BB%A3%E7%A0%81)「MCC / MNC」进行检测
基于SIM卡的[移动设备网络代码](https://zh.wikipedia.org/wiki/%E7%A7%BB%E5%8A%A8%E8%AE%BE%E5%A4%87%E7%BD%91%E7%BB%9C%E4%BB%A3%E7%A0%81)「MCC / MNC」检测不在此模块解决范围
地图相关功能的开启与自定义

示例1: 查看国际版地图数据并启用指南针经纬度，同时保持中国大陆地区的搜索正常，兴趣点(POI)内容正常，导航服务正常
动态配置为美国等非中国大陆地区
调度服务为中国大陆版（高德）
导航服务为中国大陆版（高德）
示例2: 查看国际版地图数据和公共指南，并且使国际地区的搜索正常，兴趣点(POI)内容正常
动态配置为美国等非中国大陆地区
调度服务为国际版
注：[⌚️ WATCH](safari-reader://github.com/VirgilClyne/iRingo/wiki/%E2%8C%9A%EF%B8%8F-%EF%A3%BFWATCH)部分功能有单独的设置面板，不随[📍定位服务](safari-reader://github.com/VirgilClyne/iRingo/wiki/%F0%9F%93%8D-%E5%AE%9A%E4%BD%8D%E6%9C%8D%E5%8A%A1)模块内的配置而变更
功能列表

默认(Defaults)配置文件终结点(Endpoint)
链接:
通用: https://configuration.ls.apple.com/config/defaults
已知启用的功能
地图-路线-步行-现实世界中的路线
地图-路线-步行-导航准确性
地图-为“地图”提供助力-评分与照片
地图-为“地图”提供助力-显示评分和照片建议
PEP 地区(GCC, Geo Country Code)检测
链接:
通用: https://gspe1-ssl.ls.apple.com/pep/gcc
已知影响的功能
 强制更改基于网络的地区检测结果至模块指定地区
 协助激活Apple News
 协助激活「来自APPLE的内容\来自APPLE的建议\Siri建议」(激活后不需要保持定位服务模块一直启用)
 指南针的海拔经纬度功能
 询问Siri切换为国际版（维基百科）
 SIM卡设备会因「MCC / MNC」检测回退至国内版（百度百科)
已知附带影响
 天气的数据源
 Siri建议的服务器分配
 iTunes Store的CDN分配
 Apple Music的版权问题
 Apple Maps的地区版本
 Apple News的可用性判断(可通过其他模块单独修改)
 待发现
通告(Announcements)配置文件终结点(Endpoint)
链接:
通用: https://gspe35-ssl.ls.apple.com/config/announcements
已知影响的功能
 无已知影响
动态(Dynamic)配置文件
链接:
国际版: https://gspe35-ssl.ls.apple.com/geo_manifest/dynamic/config
已知影响的功能
 地图所使用的具体功能和服务的endpoint下发
 地图内公共指南(来自第三方机构的城市与景点旅游指南)
 指南针的海拔经纬度功能
调度(Dispatcher)服务终结点(Endpoint)
链接:
国际版: https://gsp-ssl.ls.apple.com/dispatcher.arpc
高德版: https://dispatcher.is.autonavi.com/dispatcher
已知影响的功能
 定位的偏移纠正
 地图内公共指南(来自第三方机构的城市与景点旅游指南)
 地图内查询与搜索功能
 地图内地标与地点的基础信息
 地图内兴趣点(POI)的高级信息(来自大众点评或Yelp等第三方的商户信息)
导航(Directions)服务终结点(Endpoint)
链接:
国际版: https://gsp-ssl.ls.apple.com/directions.arpc
高德版: https://direction2.is.autonavi.com/direction
已知影响的功能
 地图的导航功能
交通状况(Traffic)服务终结点(Endpoint)
链接:
国际版: https://gspe12-ssl.ls.apple.com/traffic
高德版: https://gspe12-cn-ssl.ls.apple.com/traffic
已知影响的功能
 地图的交通浏览与路况信息
瓦片(Tiles)地图服务终结点(Endpoint)
链接:
国际版: https://gspe19-ssl.ls.apple.com/tile.vf
高德版: https://gspe19-cn-ssl.ls.apple.com/tiles
已知影响的功能
 地图的图层数据
限行政策(limit-rule)服务终结点(Endpoint)
链接:
高德版: https://limit-rule.is.autonavi.com/lpr/rules/download
已知影响的功能
 地图的基于车牌号和限行政策的导航功能
配置方法

方法1: 直接使用
默认开启所有功能，基于网络的地区检测设置为🇺🇸美国，定位服务默认配置启用所有已知功能。
方法2: 配合BoxJs及订阅使用
安装方法及下载链接详见: [🧰 BoxJs](safari-reader://github.com/VirgilClyne/iRingo/wiki/%F0%9F%A7%B0-BoxJs)
方法3: 配合argument字段使用:
此方法可以将相关脚本及配置固化到Loon、Surge或Stash的配置文件中
Loon与Surge可以使用[@baranwang](https://github.com/baranwang)的[Surge模块Argument代理](https://sgmodule-argument-proxy.vercel.app/)直接生成带配置的专属模块
[Surge模块Argument代理](https://sgmodule-argument-proxy.vercel.app/)的[使用说明](https://github.com/baranwang/sgmodule-argument-proxy#readme)
argument内容如下:
🆕V2版:
Switch=true&PEP.GCC=US&Geo_manifest.Dynamic.Config.Country_code.watchOS=US&Config.Defaults.LagunaBeach=true&Config.Defaults.GEOAddressCorrection=true&Config.Defaults.LookupMaxParametersCount=true&Config.Defaults.LocalitiesAndLandmarks=true&Config.Defaults.PedestrianAR=true&Config.Defaults.6694982d2b14e95815e44e970235e230=true&Config.Defaults.OpticalHeading=true&Config.Defaults.UseCLPedestrianMapMatchedLocations=true
安装链接

🆕V3版

V3版，支持通过BoxJs面板控制具体功能，随数据挖掘工作进展，未来会增加更多功能
Loon:
需要[2.1.20(406)](https://t.me/LoonNews/673)及以上版本
🆕点击一键安装: [Location.plugin](https://api.boxjs.app/loon/import?plugin=https://github.com/VirgilClyne/iRingo/raw/main/plugin/Location.plugin)
插件链接: [Location.plugin](safari-reader://github.com/VirgilClyne/iRingo/raw/main/plugin/Location.plugin)
Quantumult X:
Quantumult X 不支持指定“调度器”“导航”“交通状况”“瓦片地图”的服务版本
🆕点击一键安装: [Location.qxrewrite](https://api.boxjs.app/quanx/add-resource?remote-resource=%7B%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fgithub.com%2FVirgilClyne%2FiRingo%2Fraw%2Fmain%2Fqxrewrite%2FLocation.qxrewrite%2Ctag%3D%EF%A3%BF%20iRingo%3A%20Location%20%26%20Map%22%5D%7D)
重写链接: [Location.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/raw/main/qxrewrite/Location.qxrewrite)
Surge(Shadowrocket):
🆕点击一键安装(Shadowrocket): [Location.sgmodule](https://api.boxjs.app/shadowrocket/install?module=https://github.com/VirgilClyne/iRingo/raw/main/sgmodule/Location.sgmodule)
模块链接: [Location.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/raw/main/sgmodule/Location.sgmodule)
Stash:
覆写链接: [Location.stoverride](safari-reader://github.com/VirgilClyne/iRingo/raw/main/stoverride/Location.stoverride)
V1.5版

已归档，不再更新
V1.5版，直接返回构造的本地请求”的新实现方式
由“改写返回的网络请求”变更为“直接返回构造的本地请求”，过程中不进行实际的网络请求，不进行联网操作，全本地完成。（可理解为本地劫持返回抢答结果）
Loon:
修改地区检测为🇺🇸US:[Geo_Services.plugin](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/plugin/Geo_Services.plugin?raw=true)
Quantumult X:
修改地区检测为🇺🇸US:[Geo_Services.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/qxrewrite/Geo_Services.qxrewrite?raw=true)
Surge (Shadowrocket):
修改地区检测为🇺🇸US:[Geo_Services.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services.sgmodule?raw=true)
修改地区检测为🇨🇳CN:[Geo_Services_CN.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_CN.sgmodule?raw=true)
修改地区检测为🇬🇧UK:[Geo_Services_UK.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_UK.sgmodule?raw=true)
修改地区检测为🇭🇰HK:[Geo_Services_HK.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_HK.sgmodule?raw=true)
修改地区检测为🇹🇼TW:[Geo_Services_TW.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_TW.sgmodule?raw=true)
修改地区检测为🇯🇵JP:[Geo_Services_JP.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_JP.sgmodule?raw=true)
修改地区检测为🇦🇺AU:[Geo_Services_AU.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_AU.sgmodule?raw=true)
🧪测试版

已归档，不再更新
🧪测试版,比🆕新版新增修改定位服务配置文件的功能(🚧测试中，随时可能不可用):
Loon:
[Location_Services.beta.plugin](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/plugin/Location_Services.beta.plugin?raw=true)
Quantumult X:
[Location_Services.beta.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/qxrewrite/Location_Services.beta.qxrewrite?raw=true)
Surge (Shadowrocket):
[Location_Services.beta.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Location_Services.beta.sgmodule?raw=true)
V1版

已归档，不再更新
V1版，改写返回的网络请求的旧实现方式
Loon:
修改地区检测为🇨🇳CN:[Geo_Services_CN.plugin](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/plugin/Geo_Services_CN.plugin?raw=true) (Author:@Tartarus2014)
修改地区检测为🇺🇸US:[Geo_Services_US.plugin](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/plugin/Geo_Services_US.plugin?raw=true) (Author:@Tartarus2014)
修改地区检测为🇯🇵JP:[Geo_Services_JP.plugin](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/plugin/Geo_Services_JP.plugin?raw=true)
Quantumult X:
修改地区检测为🇨🇳CN:[Geo_Services_CN.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/qxrewrite/Geo_Services_CN.qxrewrite?raw=true)
修改地区检测为🇺🇸US:[Geo_Services_US.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/qxrewrite/Geo_Services_US.qxrewrite?raw=true)
修改地区检测为🇯🇵JP:[Geo_Services_JP.qxrewrite](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/qxrewrite/Geo_Services_JP.qxrewrite?raw=true)
Surge (Shadowrocket):
修改地区检测为🇺🇸US:[Geo_Services_US.sgmodule](safari-reader://github.com/VirgilClyne/iRingo/blob/main/Archive/sgmodule/Geo_Services_US.sgmodule?raw=true)
更新日志

v3.0.0
优化与修复
重构代码
修复Bug
v2.1.2
优化与修复
改变修改检测地区代码的方式（改写返回的网络请求），已提高兼容性
修改在线plist文件解析器链接地址
修复HTTP连接状态代码检测
修复并提升getENV()函数
v2.1.1
功能更新
增加定位服务配置文件配置文件修改功能
优化与修复
采用请求与回复脚本分离的设计方式，缩短运行时间
采用新的$done方式，并不在脚本运行初期创建对象
v2.0.x
功能更新
新增BoxJs面板支持，可以自定义地区代码
优化与修复
采用全新的环境变量设置(setENV)功能来存储设置、缓存和配置
支持全新的argument配置方法，支持深路径配置写入