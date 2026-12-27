# 淮阴师范学院 · 长江路校区 3D 漫游

> 个人兴趣制作的网页版 3D 校园漫游体验（非官方作品）。免下载安装，打开浏览器即可在电脑或手机上云逛淮阴师范学院长江路校区。

**在线体验地址：** [https://hnu.loc.cc/](https://hnu.loc.cc/)

<p align="center">
  <img src="./使用说明图文详解/3D校园使用说明-00-封面.jpg" alt="淮师长江路校区3D漫游使用说明封面" width="420" />
</p>

---

## 快速开始

### 方式一：在线直接试玩（推荐）

直接打开 [https://hnu.loc.cc/](https://hnu.loc.cc/)，支持电脑与手机浏览器访问（推荐 Chrome、Edge 或 Safari）。

### 方式二：下载到本地离线运行

1. 点击本仓库右上角 **Code → Download ZIP** 下载压缩包（或执行 `git clone` 克隆仓库）。
2. 解压后，**直接双击 `index.html`** 即可离线游玩，无需联网、无需安装任何运行环境。
3. 如需以本地 HTTP 服务运行（方便局域网共享或浏览器调试），可在项目根目录执行：

```bash
python3 -m http.server 8000
```

随后在浏览器中打开 `http://localhost:8000` 即可。

### 方式三：自行托管 / GitHub Pages 部署

本项目为纯静态网页资源，无需后端服务：

- **GitHub Pages**：在仓库 `Settings → Pages` 中将 Source 设为当前分支根目录（`/`）即可生成访问链接。
- **任意静态空间**：将整个目录上传至普通静态网页服务器即可供手机与电脑端打开。

### 卡顿优化与帧率测试

- **画面卡顿**：点击页面右上角最后一个「设置」图标，将画质调低（支持 `自动 / 极致 / 高 / 中 / 低` 五档）。
- **设备帧率测试**：双击根目录下的 [`流畅度测试.html`](./流畅度测试.html) 可直接测试当前设备的运行帧数。

---

## 电脑端快捷键速查

> 手机端可直接通过屏幕左下角虚拟摇杆、右侧触控区及顶部功能栏操作。

| 按键 | 功能说明 |
| :--- | :--- |
| `W` `A` `S` `D` | 前后左右移动 |
| `Shift` | 奔跑 |
| `Space`（空格） | 跳跃 |
| `鼠标左键` / `Esc` | 点击画面锁定视角 / 按 `Esc` 松开鼠标 |
| `E` | 切换骑车模式 |
| `G` | 切换航拍模式 |
| `V` | 四季漫游（春夏秋冬各一条路线，由南到北飞遍全校） |
| `B` | 切换人物角色 |
| `T` | 调节时间、季节与天气 |
| `M` | 打开全校地图（找楼、带路、直达） |
| `N` | 切换楼名标签显示 |
| `H` | 隐藏 / 恢复全部界面按钮（便于干净截图） |
| `F` | 切换全屏 |
| `P` | 显示 / 隐藏实时帧数（FPS） |

---

## 使用说明图文详解

共 12 个核心功能模块，每个功能对应一张图文说明（点击任意图片可查看大图）：

<table>
  <tr>
    <td align="center" width="50%">
      <strong>01 · 进入校园</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-01-进入校园.jpg" alt="01-进入校园" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>02 · 步行</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-02-步行.jpg" alt="02-步行" width="380" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>03 · 骑车</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-03-骑车.jpg" alt="03-骑车" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>04 · 航拍</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-04-航拍.jpg" alt="04-航拍" width="380" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>05 · 四季漫游</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-05-四季漫游.jpg" alt="05-四季漫游" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>06 · 换人物</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-06-换人物.jpg" alt="06-换人物" width="380" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>07 · 季节天气</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-07-季节天气.jpg" alt="07-季节天气" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>08 · 地图</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-08-地图.jpg" alt="08-地图" width="380" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>09 · 带路</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-09-带路.jpg" alt="09-带路" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>10 · 打卡</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-10-打卡.jpg" alt="10-打卡" width="380" />
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <strong>11 · 截图</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-11-截图.jpg" alt="11-截图" width="380" />
    </td>
    <td align="center" width="50%">
      <strong>12 · 设置</strong><br /><br />
      <img src="./使用说明图文详解/3D校园使用说明-12-设置.jpg" alt="12-设置" width="380" />
    </td>
  </tr>
</table>

---

## 目录结构

```text
.
├── index.html                 # 3D 校园漫游主入口（支持双击离线打开）
├── 流畅度测试.html            # 设备性能与帧率测试页
├── 使用说明.txt               # 精简版纯文本使用说明
├── README.md                  # 本说明文档
├── 使用说明图文详解/          # 13 张功能模块图文详解（封面 + 12 项功能）
└── game/
    ├── game.js                # 核心逻辑与渲染脚本
    ├── game.css               # 界面样式表
    ├── LICENSES.txt           # 第三方素材与开源许可声明
    └── data/                  # 3D 场景、建筑、人物与贴图分包资源（0.js ~ 7.js）
```

---

## 更新计划与反馈

当前版本因个人时间精力原因短期内暂不更新，计划于 **2027 年暑期（新生开学前）** 再集中打磨与迭代一版。  
游玩过程中如发现建筑位置、细节出入或功能 Bug，或者有希望新增的功能与彩蛋，欢迎提交 **Issue** 记录，后续更新时会一并整理优化。

---

## 声明与开源致谢

- 本作品为**个人学习交流制作的非官方作品**，与学校无隶属关系；校名与校徽归**淮阴师范学院**所有，仅作标识展示。
- 建筑外观依据公开照片、卫星图与街景观察重新建模，页面内不含任何实景照片或地图瓦片。
- 第三方数据、引擎、动作与字体许可如下（完整条款见 [`game/LICENSES.txt`](./game/LICENSES.txt)）：
  - **OpenStreetMap** 地图数据（ODbL 1.0）
  - **three.js r187**（MIT License）
  - **Microsoft Rocketbox** 动作数据（MIT License）
  - **Poly Haven** 材质 / **MakeHuman** 基础手部体积（CC0 1.0）
  - **知芒星、马善政楷书、刘建毛草、佑字朴、思源黑体/宋体**（SIL Open Font License 1.1）
