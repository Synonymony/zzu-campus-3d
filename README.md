![郑州大学主校区全景，东门、图书馆、钟楼与本源体育场沿画面中轴依次展开](./images/campus.jpg)

<h1 align="center">郑州大学主校区三维模型</h1>
<p align="center">Zhengzhou University · Main Campus in 3D</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/Synonymony/zzu-campus-3d/main/zzu-campus.glb"><strong>下载 GLB · 93.9 MB</strong></a>
  &emsp;·&emsp;
  <a href="https://raw.githubusercontent.com/Synonymony/zzu-campus-3d/main/main-campus.bin">下载 MHU4 · 81.5 MB</a>
  &emsp;·&emsp;
  <a href="#如何打开">打开模型</a>
</p>

从长椿路的东门向西望，校名石、启明广场、图书馆和钟楼连成一线。越过红砖教学楼和眉湖，远处是本源体育场的白色看台。

![沿东门中轴俯瞰启明广场、图书馆、钟楼与本源体育场](./images/axis.jpg)

## 校园掠影

以下画面来自原生三维预览，点击图片可查看大图。

<table>
  <tr>
    <td width="50%" align="center">
      <a href="./images/east.jpg"><img src="./images/east.jpg" width="100%" alt="东门门楼与门内的校名石"></a><br>
      <strong>东门</strong>
    </td>
    <td width="50%" align="center">
      <a href="./images/south.jpg"><img src="./images/south.jpg" width="100%" alt="从南门望向五星广场和综合管理中心"></a><br>
      <strong>南门</strong>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./images/library.jpg"><img src="./images/library.jpg" width="100%" alt="从东门上空斜望启明广场和图书馆"></a><br>
      <strong>启明广场</strong>
    </td>
    <td width="50%" align="center">
      <a href="./images/tower.jpg"><img src="./images/tower.jpg" width="100%" alt="钟楼与元和广场的放射状铺装"></a><br>
      <strong>元和广场</strong>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./images/shore.jpg"><img src="./images/shore.jpg" width="100%" alt="眉湖东岸林荫道与核心教学区"></a><br>
      <strong>眉湖东岸</strong>
    </td>
    <td width="50%" align="center">
      <a href="./images/plaza.jpg"><img src="./images/plaza.jpg" width="100%" alt="旗台、水池与综合管理中心"></a><br>
      <strong>五星广场</strong>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="./images/stadium.jpg"><img src="./images/stadium.jpg" width="100%" alt="本源体育场和周边运动场地"></a><br>
      <strong>本源体育场</strong>
    </td>
    <td width="50%" align="center">
      <a href="./images/dorm.jpg"><img src="./images/dorm.jpg" width="100%" alt="菊园宿舍的折线形楼体与端部退台"></a><br>
      <strong>菊园</strong>
    </td>
  </tr>
</table>

## 如何打开

建议下载 **zzu-campus.glb**。在 Blender 中选择「文件 → 导入 → glTF 2.0」，打开文件后切到「材质预览」，按 Home 查看全景。也可使用支持 glTF 2.0 和顶点颜色的三维查看器。

| 文件 | 用途 | 内容 |
| --- | --- | --- |
| [zzu-campus.glb](./zzu-campus.glb) | 通用三维场景 | 以米为单位，Y 轴向上，东为 +X，北为 −Z。建筑和地面按空间分块，植被按树型分组。颜色来自顶点色和材质，无需额外纹理文件。 |
| [main-campus.bin](./main-campus.bin) | 原生渲染数据 | 自定义 MHU4 小端格式，含 4,492,418 个静态顶点、2,956,161 个三角面和 23,081 条植被记录。需要配套渲染器，无法当作普通 glTF 缓冲区打开。 |

本页十张图片均由原生渲染器在「晴天·光影」模式下拍摄。

GLB 保留了植被的位置、朝向、高度和六类树型，使用航拍级网格。窗面反射、水波、细叶、天空和实时光影由原生渲染器计算。外部查看器中的效果会随光源和环境变化。

## 资料和精度

本项目为个人制作的非官方校园模型。依据校园总平面图、航拍与地面照片估算建筑的外形、相对位置和尺度。部分背立面、屋顶设施、植被和周边建筑为推测性复原，适合浏览、构图和场景研究，不适用于测量、施工或精确导航。

地理数据来自 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，相关地理数据库适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。校名、校徽及各标识归相应权利人所有。本仓库只收录模型、渲染截图和说明文件。

<details>
<summary>文件校验值（SHA-256）</summary>

```text
04acf3b292d00b2ebc97373ca659d0558448b49231fffdf60bec1bba48e36eca  zzu-campus.glb
ad8a8deb6cdc90d6ddef5f2bf1a0b1973012f693c55477109bd9840d649182f8  main-campus.bin
```
</details>
