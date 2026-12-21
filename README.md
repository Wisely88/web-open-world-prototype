# 网页开放世界原型（Web Open World Prototype）

一个可直接在浏览器游玩的风格化开放世界原型，单文件构建：所有模型、贴图与音频资产均已内联进 `index.html`，下载后双击即可游玩，也可部署到任意静态托管（如 GitHub Pages）。

## 玩法

- 第三人称探索：WASD / 方向键移动，Shift 疾跑，空格跳跃
- 鼠标拖动转视角，滚轮缩放；移动端虚拟摇杆 + 跳跃按钮
- 收集发光水晶，探索村庄、湖泊、风车、遗迹等地标
- 昼夜循环、小地图、FPS/区块 HUD、自动/高/中/低画质档位
- 自适应分层音乐：探索 / 疾跑 / 村庄 / 湖边 / 遗迹 / 夜晚 / 高处七个状态交叉淡化，首次点击开启声音

## 技术栈

- Three.js + WebGL 渲染，原生 HTML / CSS / JavaScript，无后端、无框架
- 自定义卡通渲染（toon 色阶、描边、ACES 色调映射、PCFSoft 阴影、大气雾）
- 程序化高度场地形 + 六层贴图混合；5×5 区块流式加载；InstancedMesh 实例化植被/岩石
- glTF/GLB 手工资产 + 骨骼动画状态机；自研第三人称角色控制器（无物理引擎）
- 渐进式资产加载：首屏核心资产优先、并发上限、超时重试与看门狗
- Web Audio API 自适应音乐与程序化环境声/音效；采样分轨 ogg + mp3 双格式

## 素材来源（Credits）

- 角色：KayKit Adventurers（CC0）
- 植被 / 村庄 / 道具：Quaternius Stylized Nature MegaKit、Medieval Village / Fantasy Props MegaKit（CC0）
- 地标：KayKit Medieval Hexagon（CC0）
- 地形贴图：Grab3D 风格化 PBR 贴图
- 音乐采样：VSCO 2（CC0），离线渲染为分轨

美术风格仅借鉴绘画感卡通渲染语言，角色与场景均为原创设计，不包含任天堂素材。

## 备份说明

本仓库为 2026-12-21 的项目备份快照（单文件构建版）。后续迭代以 Muse 中的 Space 为准，重要版本再同步到此处。
