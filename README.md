# 郑州大学主校区三维模型

**Zhengzhou University · Main Campus**　/　郑州高新区 · 长椿路

从东门穿过启明广场，沿图书馆、钟楼和核心教学区走到眉湖。模型还包括南门与五星广场、厚山、教学组团、学生生活区、运动场和部分校外街区。

[下载通用模型 GLB · 59.3 MB](https://raw.githubusercontent.com/Synonymony/zzu-campus-3d/main/zzu-campus.glb)　·　[下载原生网格 MHU4 · 50.7 MB](https://raw.githubusercontent.com/Synonymony/zzu-campus-3d/main/main-campus.bin)

![午后主校区鸟瞰，画面右侧是图书馆和钟楼，左上方是本源体育场](images/campus.jpg)

## 如何打开

建议下载 **zzu-campus.glb**。在 Blender 中选择「文件 → 导入 → glTF 2.0」，打开文件后切到「材质预览」，按 Home 查看全景。也可使用支持 glTF 2.0 和顶点颜色的三维查看器。

| 文件 | 用途 | 内容 |
| --- | --- | --- |
| [zzu-campus.glb](./zzu-campus.glb) | 通用三维场景 | 以米为单位，Y 轴向上，东为 +X，北为 −Z。建筑和地面按空间分块，植被按树型分组。颜色来自顶点色和材质，无需额外纹理文件。 |
| [main-campus.bin](./main-campus.bin) | 原生渲染数据 | 自定义 MHU4 小端格式，含 2,819,637 个静态顶点、1,808,574 个三角面和 16,476 条植被记录。需要配套渲染器，无法当作普通 glTF 缓冲区打开。 |

### 通用模型预览

下图为 Three.js 直接加载 GLB 的效果。文件保留了植被的位置、朝向、高度和六类树型，使用航拍级网格。窗面反射、水波、细叶、天空和实时光影由原生渲染器计算，外部查看器中的效果随光源和环境而变。

![Three.js 加载 GLB 的校园俯瞰](images/glb.jpg)

## 原生渲染画面

![从东门外沿中轴望向校名石和图书馆](images/axis.jpg)

| 五星广场与综合管理中心 | 眉湖与核心教学区 |
| --- | --- |
| ![五星广场草坪、华灯和行政楼](images/plaza.jpg) | ![眉湖岸线和教学楼](images/shore.jpg) |
| **荷园生活区** | **菊园折楼** |
| ![荷园两座餐厅及中间的生活服务楼](images/heyuan.jpg) | ![菊园折线形宿舍及端部退台](images/dorm.jpg) |

## 资料和精度

本项目为个人制作的非官方校园模型。依据校园总平面图、航拍与地面照片估算建筑的外形、相对位置和尺度。部分背立面、屋顶设施、植被和周边建筑为推测性复原，适合浏览、构图和场景研究，不适用于测量、施工或精确导航。

地理数据来自 © [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)，相关地理数据库适用 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。校名、校徽及各标识归相应权利人所有。本仓库只收录模型、渲染截图和说明文件。

<details>
<summary>文件校验值（SHA-256）</summary>

```text
37956abc8bb0be785dabc26dae14918a0fbecca7d408f9b983ef322ed961689e  zzu-campus.glb
7ffdd6340d5efa6059afb7afe9a8008b414de07c223db3cf796825860b52d58c  main-campus.bin
```
</details>
