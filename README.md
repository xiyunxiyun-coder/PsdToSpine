# PsdToSpine

把 Photoshop 的 `.psd` 直接转成 **Spine 用的 JSON + 拆好的图层 PNG**，不需要装 Photoshop。

**这个工具主要就是用来导入 Spine 的**：导出的 `xxx.json` 和 `images/` 一起丢进 Spine，就是一套能直接摆骨骼、做动画的图集。标签规则、坐标算法、绘制顺序跟 Esoteric Software 官方的 PhotoshopToSpine 脚本完全一致。

## 下载

| 版本 | 文件 | 说明 |
| --- | --- | --- |
| 1.0.0 | [PsdToSpine-1.0.0-win-x64.zip](PsdToSpine-1.0.0-win-x64.zip) | Windows x64，自带 JRE，解压即用（56 MB） |

## 怎么启动

1. 解压**整个**文件夹再运行 —— exe 不能单独拷走，`app/` 和 `runtime/` 两个文件夹必须跟它在一起
2. 双击 `PsdToSpine.exe`
3. 选 PSD → 选输出目录 → 点「开始导出」

## 输出结构

```
输出目录/
├─ 你的文件名.json
└─ images/
   ├─ 图层名.png
   └─ 皮肤名/图层名.png
```

## 界面选项

| 选项 | 说明 |
| --- | --- |
| 格式 | 默认 Spine 3.8；用 4.x 的 Spine 必须切到 4.x，版本不对 Spine 会拒绝打开 |
| 裁剪透明边 | 等价 Photoshop 的 `trim(TRANSPARENT)` |
| 边距 | 裁完之后在外圈留几像素 |
| 缩放 | 1–100% |
| 整图模板 | 额外输出一张合成好的整图，方便肉眼对照 |

## 图层名标签

贴在图层名或组名最后的方括号里，**大小写不敏感**：

| 标签 | 作用 |
| --- | --- |
| `[bone]` | 组 → 组内图层挂到同名骨骼，骨骼位置取组内最后一个可见图层的中心 |
| `[slot]` | 组 → 组内图层共用一个槽位 |
| `[skin]` | 组 → 单独一套皮肤，图片输出到同名子目录 |
| `[merge]` | 组 → 组内图层合成一张图，附件名 = 组名 |
| `[folder]` | 组 → 只把图片输出到子目录，可嵌套 |
| `[ignore]` | 组/图层 → 不导出 |
| `[path:名字]` | 组/图层 → 图片文件改名，附件名不变（必须开着裁剪才生效） |

例：

```
角色.psd
├─ 身体[bone]
│  ├─ body
│  └─ arm[path:arm_alt]
├─ 受伤[skin]
│  └─ head
└─ 特效[merge]
   ├─ fx_a
   └─ fx_b
```

## 命令行

```bat
PsdToSpine.exe 角色.psd -o D:\out
```

| 参数 | 说明 |
| --- | --- |
| `-o` | 输出目录 |
| `--images` | 图片目录 |
| `--json` | 指定 json 路径 |
| `--scale` | 1–100 |
| `--padding` | 边距 |
| `--format` | `3.8` \| `4.1` |
| `--origin x,y` | 原点偏移 |
| `--no-trim` / `--template` / `--no-json` | 关裁剪 / 出整图 / 不出 json |
| `--ignore-hidden` / `--keep-background` | 忽略隐藏图层 / 保留「背景」图层 |

## 导入到 Spine

- **界面**：文件 → 导入数据，选 json；图片按 json 里的 `./images/` 自动找，所以 json 和 images 要放在一起。
- **命令行**：`Spine.exe -i 你的.json -o 你的.spine -r`

## 注意

- 只读 PSD，不会改动原文件、图层名、颜色
- 输出目录里同名的 json 和 png 会被覆盖
- 只支持 `.psd`（8/16 位 RGB、灰度、CMYK），不支持 `.psb`
- 图层样式（投影、描边、发光）不渲染，需要先在 PS 里栅格化
- 最底下叫「背景 / Background」的图层默认忽略，要保留用 `--keep-background`
- 混合模式是公式近似，极端情况有轻微色差

---

版本 1.0.0
