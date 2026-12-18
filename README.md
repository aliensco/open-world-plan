# Earth Online · 地球复现计划

**如果每个人都复现自己最熟悉的 100 米，我们能一起拼出多大的世界？**

邀请你用 **GPT-6.3 Astra** 和熟悉的建模工具，重建一处真实地点。从每天经过的校门、一条老街、一座桥开始，让没来过的人也能走进去看看。欢迎手工建模、其他工具和已有开源作品。

**[认领一个地点](https://github.com/aliensco/earth_online/issues/new?template=place.yml) · [看看大家在做什么](https://github.com/aliensco/earth_online/issues) · [贡献指南与提示词](CONTRIBUTING.md)**

## 第一站 · 广西大学

[![广西大学主校区三维地图，点击进入在线漫游](https://raw.githubusercontent.com/wcqqq1214/gxu-campus-3d/d894368d195a85d31393d6513e12bf25de79486f/docs/screenshots/readme/overview.jpg)](https://wcqqq1214.github.io/gxu-campus-3d/)

[进入校园漫游](https://wcqqq1214.github.io/gxu-campus-3d/) · [项目源码](external/gxu-campus-3d) · [出处与许可](SOURCES.md)

作品来自 [wcqqq1214](https://github.com/wcqqq1214/gxu-campus-3d)，原创部分采用 MIT。地图数据 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，遵循 ODbL。在线体验由原作者维护，可能比这里收录的版本更新。

## 探索更多地方

| 地点 | 看点 | 收录方式 |
| --- | --- | --- |
| 南宁 · 广西大学 | [主校区漫游](https://wcqqq1214.github.io/gxu-campus-3d/) | Git 子模块 |
| 重庆 · 重庆大学 | [虎溪](https://zhipenggui.github.io/cqu-campus-3d/) 与 [沙坪坝 A 区](https://zhipenggui.github.io/cqu-campus-3d/?campus=shapingba) | 外链 |
| 纽约 · 曼哈顿 | [整片城区的建筑可视化](https://github.com/rolyatmax/nyc-buildings) | 外链 |

## 这周，先做一扇校门

1. **选地点** · 搜一下已有 Issue。有同伴就加入，没人做就开一个。
2. **搭轮廓** · 用自己拍的照片或有授权的资料，先做门柱、横梁和路面。标明哪些尺寸靠估算。
3. **让别人认一认** · 发一张对比图，请熟悉这里的人指出最像和最需要修改的地方。
4. **提交作品** · 通过 Pull Request 交付模型和来源说明。也可以只贡献参考资料、纠错或推荐已有项目。

第一版能认出地点就值得分享。等相邻的作品多起来，再沿路把它们接成校园、街区和城市。

## 获取收录的项目

普通克隆只取目录和文档。按需下载广西大学项目：

```sh
git clone https://github.com/aliensco/earth_online.git
cd earth_online
git submodule update --init external/gxu-campus-3d
```

按照[上游运行说明](https://github.com/wcqqq1214/gxu-campus-3d/tree/d894368d195a85d31393d6513e12bf25de79486f#本地运行)启动。各项目保留自己的作者、许可和运行环境。当前是协作目录，各场景独立运行。
