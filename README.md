# 小米 · Blender 猫模型

**“小米”是这只灰白猫的名字。** 本项目与小米手机品牌无关。

![小米转头、抬起左前爪，再回到站姿的循环动画](docs/xiaomi-09.gif)

[Xiaomi_02_v09.blend](Xiaomi_02_v09.blend) 是小米的 09 定稿源文件，包含可编辑模型、灰白短毛、材质、骨架和基础测试动作。使用 Blender 5.3.1 制作并验证。

## 下载与打开

源文件通过 Git LFS 存储。在已安装 Git LFS 的环境中执行以下命令。

```sh
git clone https://github.com/shubolab/blender_cat_XIAOMI.git
cd blender_cat_XIAOMI
git lfs pull
```

用 Blender 打开 `Xiaomi_02_v09.blend`。如果文件只有一百多字节，进入仓库目录运行 `git lfs pull` 获取完整文件。

- 打开时为第 1 帧，实体视图显示带颜色的短毛。若使用自己的界面配置，请将实体着色的颜色来源设为“属性”，并显示“视口短毛”集合。
- 按 F12 渲染完整曲线毛发。视口毛层单独显示，不参与最终渲染。
- 时间轴共 81 帧。第 25 帧转头，第 45 帧伸爪，第 81 帧回到初始姿势。

本次定稿范围为 Blender 模型。转头时颈侧仍有局部挤压，眼睑与嘴部没有独立表情控制。未验证实时驱动或其他平台适配。
