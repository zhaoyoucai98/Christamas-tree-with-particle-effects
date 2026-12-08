# Christamas-tree-with-particle-effects
网红圣诞树代码，满屏粒子、360° 旋转，这棵圣诞树亮得不像代码做的。
我先查看仓库文件结构和 README 再根据项目实际用的技术写成可复现的完整流程。## 项目是什么？

这是一个纯前端的粒子圣诞树：

- 单文件项目：只有 `index.html`
- 三维粒子效果由 Three.js 实现
- 已内置 Three.js 和相关插件，无需额外下载依赖
- 打开浏览器即可运行，不需要安装 Node.js
- 仓库地址：https://github.com/zhaoyoucai98/Christamas-tree-with-particle-effects

---

## 方法一：最快速地在自己电脑打开（推荐）

适合只想体验效果、不需要修改代码的朋友。

### Windows 用户

1. 打开项目网页：
   https://github.com/zhaoyoucai98/Christamas-tree-with-particle-effects

2. 点击绿色的 **Code** 按钮。

3. 点击 **Download ZIP** 下载压缩包。

4. 找到下载的 ZIP 文件，右键选择：
   - Windows 11：**显示更多选项 → 全部解压缩**
   - 或直接在压缩文件管理器中选择“解压到”。

5. 进入解压后的文件夹。

6. 双击打开：

```text
index.html
```

7. 浏览器应该会自动打开粒子圣诞树。

> 如果浏览器阻止了页面运行，请不要直接给别人发压缩包里的某个文件，而是先解压完整文件夹，再在浏览器中打开 `index.html`。

---

### macOS 用户

1. 下载项目 ZIP 压缩包。

2. 双击 ZIP 文件进行解压。

3. 进入解压后的项目文件夹。

4. 双击 `index.html`。

5. 页面会在默认浏览器中打开。

---

## 方法二：放到手机上看

### iPhone / iPad

最简单的方法是用二维码或链接直接打开 GitHub Pages。

如果项目作者还没有开启 GitHub Pages：

1. 在 GitHub 仓库中点击 **Settings**
2. 左侧选择 **Pages**
3. 在 **Build and deployment**
   - **Source** 选择 **Deploy from a branch**
4. **Branch** 选择 `main`
5. 文件夹选择 `/(root)`
6. 点击 **Save**

几分钟后页面顶部或 Pages 页面会显示公开网址，通常类似：

```text
https://zhaoyoucai98.github.io/Christamas-tree-with-particle-effects/
```

手机浏览器打开这个网址即可。

### Android

同样可以：

- 直接打开公开网址
- 把网址发送到手机
- 保存为浏览器书签
- 或使用 Chrome 的“添加到主屏幕”

---

## 方法三：使用 VS Code 本地服务器打开

这是最适合想看代码、修改代码的朋友。

### 第一步：下载并安装 VS Code

下载地址：

https://code.visualstudio.com/

安装完成后打开 VS Code。

### 第二步：下载项目

打开终端：

#### Windows

按：

```text
Win + R
输入 cmd
按回车
```

#### macOS

按：

```text
Command + 空格
输入 Terminal
按回车
```

执行：

```bash
git clone https://github.com/zhaoyoucai98/Christamas-tree-with-particle-effects.git
cd Christamas-tree-with-particle-effects
code .
```

没有安装 Git 时，可以改成：

1. 在 GitHub 仓库点击 **Download ZIP**
2. 解压
3. 打开 VS Code
4. 点击 **文件 → 打开文件夹**
5. 选择解压后的项目文件夹

### 第三步：安装 Live Server

在 VS Code 中：

1. 点击左侧扩展按钮
2. 搜索 **Live Server**
3. 安装作者为 **Ritwick Dey** 的扩展

### 第四步：启动项目

1. 在 VS Code 左侧打开 `index.html`
2. 右键编辑区
3. 点击 **Open with Live Server**

浏览器会打开一个地址，通常是：

```text
http://127.0.0.1:5500/index.html
```

修改项目后保存，浏览器通常会自动刷新。

---

## 方法四：直接通过本地服务器运行

不使用 VS Code，也可以使用 Python。

### 检查是否安装 Python

打开终端，输入：

```bash
python --version
```

如果显示版本号，说明已安装。

进入项目目录：

```bash
cd Christamas-tree-with-particle-effects
```

启动服务器：

```bash
python -m http.server 5500
```

然后在浏览器打开：

```text
http://localhost:5500
```

关闭服务器：

```text
按 Ctrl + C
```

macOS 如果找不到 `python`，尝试：

```bash
python3 -m http.server 5500
```

---

## 页面都有哪些功能？

打开页面后会看到：

### 顶部按钮

- **开启星穹声景**：开启页面音效
- **纯净观赏**：隐藏标题和控制信息
- 再次点击可退出纯净模式

浏览器通常要求先点击页面，音频才会播放。

### 底部控制栏

- **重播运镜**：重新播放开场运镜
- **四幕循环**：连续播放四个场景
- **一·奇点**：微尘聚合
- **二·旋涡**：粒子形成旋涡
- **三·成树**：粒子组合成圣诞树
- **四·星散**：粒子飞散到深空
- **释放引力波**：触发中心能量脉冲
- **自动环绕**：让视角自动转动

### 鼠标操作

- 移动鼠标：搅动星尘
- 点击画面：释放引力脉冲
- 拖动画面：自由调整视角
- 滚动滚轮：放大或缩小
- 使用触屏：拖动或点击可以触发效果

---

## 为什么有些电脑打不开？

### 原因一：浏览器太旧

建议使用：

- Chrome
- Edge
- Firefox
- Safari

不要使用系统内置的旧版浏览器。

### 原因二：显卡不支持 WebGL

先尝试：

1. 更新显卡驱动
2. 更新浏览器
3. 在 Chrome 地址栏打开：

```text
chrome://gpu
```

确认 **WebGL** 是否正常启用。

如果画面黑屏，可以尝试：

- 关闭硬件加速后重新打开浏览器
- 或换一台支持 WebGL 的电脑
- 在笔记本上把浏览器切换到独立显卡运行

### 原因三：压缩包没有解压

不要只把 `index.html` 单独发给朋友。虽然这个项目的依赖是内置的，但完整解压仍然是最稳妥的方式。

### 原因四：用了文件管理器直接预览

例如直接打开压缩包中的文件可能导致资源加载异常。

正确方式：

1. 解压 ZIP
2. 进入文件夹
3. 再打开 `index.html`

---

## 发给朋友时怎么分享？

推荐分享公开网址：

```text
https://zhaoyoucai98.github.io/Christamas-tree-with-particle-effects/
```

如果还没有开启 GitHub Pages：

- 发仓库链接：
  https://github.com/zhaoyoucai98/Christamas-tree-with-particle-effects
- 或把整个项目 ZIP 压缩包发给朋友
- 让朋友解压并双击 `index.html`

不建议只截图或只发一个 `.html` 文件以外的子文件。

---

## 修改者快速上手

项目核心都在 [index.html](https://github.com/zhaoyoucai98/Christamas-tree-with-particle-effects/blob/main/index.html)。

常见可修改位置：

- 粒子数量：约第 299 行附近的 `TREE_COUNT`
- 圣诞树高度：约第 300 行附近的 `TREE_HEIGHT`
- 圣诞树底部大小：约第 301 行附近的 `BASE_RADIUS`
- 背景星空数量：约第 605 行附近的 `BG_COUNT`
- 页面标题：约第 164 行附近的标题文字
- 场景名称：约第 751 行附近的 `ACT_NAMES`
- 光晕强度：约第 238 行附近的 `UnrealBloomPass`

修改后保存，Live Server 页面会自动刷新。
