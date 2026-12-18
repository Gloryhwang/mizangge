<div align="center">

<img src="img/icon.png" width="160" alt="密藏阁" />

<h1>密藏阁 · Mikkyo Reader</h1>

<p><strong>把一整阁东密藏经，装进一部手机。</strong></p>

<p>大正藏密教部全收 · 全程离线 · 简繁互查 ｜ 竖排 · 补图 · OLED 纯黑</p>

<p>
  <a href="#-安装"><img alt="Version" src="https://img.shields.io/badge/版本-v1.2.2-A0522D?style=for-the-badge"></a>
  <a href="#-安装"><img alt="Platform" src="https://img.shields.io/badge/平台-Android-2C3E50?style=for-the-badge&logo=android"></a>
  <a href="#-数据来源与授权"><img alt="Data" src="https://img.shields.io/badge/经藏-CBETA_2026.R2-B8860B?style=for-the-badge&logo=book"></a>
  <a href="#%EF%B8%8F-隐私"><img alt="Offline" src="https://img.shields.io/badge/运行-全程离线_零联网-1B4332?style=for-the-badge&logo=shield"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/代码-MIT-2C3E50?style=for-the-badge"></a>
</p>

<p>
  <a href="#-收录范围"><strong>收录</strong></a> ·
  <a href="#-功能"><strong>功能</strong></a> ·
  <a href="#-安装"><strong>安装</strong></a> ·
  <a href="#-数据来源与授权"><strong>数据与授权</strong></a> ·
  <a href="#%EF%B8%8F-随喜"><strong>随喜</strong></a>
</p>

</div>

---

<table>
<tr>
<td align="center" width="33%"><img src="img/shot-catalog.png" width="280" alt="经目"/><br/><sub>经目 · 按册分组 / 最近阅读</sub></td>
<td align="center" width="33%"><img src="img/shot-reader.png" width="280" alt="阅读"/><br/><sub>阅读 · 字号 / 卷切换 / 进度记忆</sub></td>
<td align="center" width="33%"><img src="img/shot-vert.png" width="280" alt="竖排"/><br/><sub>竖排 · 直排右起 / 全卷切换</sub></td>
</tr>
<tr>
<td align="center" width="33%"><img src="img/shot-night.png" width="280" alt="夜间"/><br/><sub>夜间 · OLED 纯黑 / 亮度滑杆</sub></td>
<td align="center" colspan="2"><sub><strong>国风双主题（宣纸 / 玄墨），字体内嵌——生僻字不离屏，断网不缺字。</strong></sub></td>
</tr>
</table>

## 📖 收录范围

- **大正藏·密教部**（第 18–21 册）全部：T848–T1420，共 **541 部 / 875 卷**，约 **423 万字**
  - 两部大经：大日经（T848）、金刚顶经（T865）、苏悉地经（T893）、瑜祇经（T867）等
  - 《大日经疏》（T1796，一行记）、《菩提心论》（T1665）、《理趣经》（T243）、《理趣释》（T1003）附收
- **318 幅经文补图**：大悲咒四十四手图等曼荼罗、法相图版，回嵌原经对应位置
- 检索支持**简繁互查**（内置 OpenCC 简繁映射，歧义字多变体匹配）
- 经文基线：**CBETA 2026.R2**

## 🧭 功能

| 分类 | 明细 |
|---|---|
| 目录 | 按册分组 · 最近阅读 · 全部经目一览 |
| 阅读 | 字号调节 · 卷切换 · 进度记忆 · 横排 / 竖排（直排右起） |
| 检索 | 全文检索 · 简繁互查 · 进度条定位 + 高亮跳转 |
| 视觉 | 宣纸 / 玄墨双主题 · 夜间 OLED 纯黑 · 亮度滑杆 |
| 辅助 | 书签 · 经文补图放大镜 · 内嵌字体（含补字 2,100+） |
| 其他 | 全程离线 · 数据内置 · 不依赖任何在线服务 |

## 📥 安装

1. 到 [**Releases**](../../releases) 下载最新的 `mizangge-vX.Y.Z.apk`
2. 安装（若提示未知来源，允许一次即可）
3. 开阁即读——无注册、无广告、无联网

> 💡 只支持 Android；个别生僻字如仍显示方框，欢迎[提 Issue](../../issues) 告知经号与卷次。

## 🔒 隐私

数据内置、运行离线，应用**不请求任何网络权限**——读什么经、读到哪一页，只留在您自己的手机里。隐私政策全文见 [gloryhwang.github.io/mizangge/privacy.html](https://gloryhwang.github.io/mizangge/privacy.html)。

## 📜 数据来源与授权

- 经文数据来自 **CBETA 电子佛典**（经 deerpark.app 底本 API 获取），依 CBETA 非营利散布授权使用，出处保留于各卷末尾
- 简繁映射数据来自 OpenCC（Apache-2.0）
- 字体：思源宋体 TC 子集 + BabelStone 补字（OFL 许可）
- 本项目代码以 [MIT](LICENSE) 许可发布；经文数据再分发请遵循 CBETA 授权条款

## 🛠️ 构建（零 gradle 依赖）

```bash
bash tools/build_apk.sh
```

依赖：JDK 17、Android SDK（build-tools 34.0.0 + platforms android-34）。
管线：aapt2 → javac → d8 → zip 打包 → zipalign → apksigner。

## ❤️ 随喜

如果它让您在斗室之中多了一炷香的时间——
**用得好，就给一颗 Star；用得顺手，就告诉一位同参。**

应用内设有「随喜支持」入口，随喜即可，无须挂怀。

## 📄 许可

[MIT](LICENSE) © 2026 · 经文数据归 CBETA 授权条款约束
