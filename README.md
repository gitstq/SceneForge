<p align="center">
  <a href="#简体中文">简体中文</a> &nbsp;|&nbsp;
  <a href="#繁體中文">繁體中文</a> &nbsp;|&nbsp;
  <a href="#english">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/three.js-r128-orange.svg" alt="Three.js">
  <img src="https://img.shields.io/badge/zero_dependencies-✓-success.svg" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/browser_native-✓-brightgreen.svg" alt="Browser Native">
</p>

<h1 align="center">SceneForge</h1>

<p align="center">
  <strong>轻量级浏览器端 3D 场景编辑器 &mdash; 零依赖，打开即用</strong><br>
  <strong>輕量級瀏覽器端 3D 場景編輯器 &mdash; 零依賴，打開即用</strong><br>
  <strong>Lightweight Browser-Based 3D Scene Editor &mdash; Zero Dependencies, Ready to Use</strong>
</p>

<p align="center">
  <img src="https://media.giphy.com/media/placeholder/demo.gif" alt="SceneForge Demo" width="600"><br>
  <em>Demo GIF placeholder / 演示 GIF 佔位 / Demo GIF placeholder</em>
</p>

---

<a id="简体中文"></a>

## 简体中文

### 🎉 项目介绍

**SceneForge** 是一款轻量级的浏览器端 3D 场景编辑器，核心理念是「打开即用、零门槛创作」。你只需要下载一个 `index.html` 文件，用浏览器打开，就可以立刻开始创建 3D 场景——无需安装任何构建工具、无需 `npm install`、无需启动本地服务器。

**解决的痛点：**

- 现有 3D 编辑器（如 Blender、Unity）安装体积庞大、学习曲线陡峭，对于快速原型验证和轻量级 3D 创作来说过于沉重。
- 基于 Web 的 3D 编辑工具大多依赖 Node.js 工具链和复杂的构建流程，开发者需要花费大量时间配置环境。
- 很多在线 3D 编辑器需要注册账号或依赖云端服务，无法离线使用。

**差异化亮点：**

- **真正零依赖**：整个项目只有一个 HTML 文件，Three.js 通过 CDN 加载，不需要任何本地依赖。
- **离线可用**：下载后即可在无网络环境下使用（CDN 资源缓存后）。
- **自包含架构**：所有 HTML、CSS、JavaScript 代码集中在单一文件中，方便分发和嵌入。
- **灵感来源**：受 Blender 的交互模式和 Unity 的场景层级面板启发，力求在浏览器中还原专业 3D 编辑器的核心体验，同时保持极致的简洁。

---

### ✨ 核心特性

| 特性 | 说明 |
|------|------|
| 🧊 **8 种基础几何体** | Box（立方体）、Sphere（球体）、Cylinder（圆柱体）、Cone（圆锥体）、Torus（圆环）、Plane（平面）、TorusKnot（环面纽结）、Dodecahedron（十二面体） |
| 🖱️ **射线拾取选择** | 点击场景中的物体即可选中，支持精确的对象选取 |
| 🔧 **变换控制器** | 平移（W）、旋转（E）、缩放（R），配备 3D Gizmo 可视化操控手柄 |
| 🎨 **材质编辑器** | 颜色选择器、金属度（Metalness）、粗糙度（Roughness）滑块、线框模式切换 |
| 💡 **灯光系统** | 环境光（Ambient）、平行光（Directional）、点光源（Point）、聚光灯（Spot），支持颜色与强度调节 |
| 📂 **场景层级面板** | 树状视图展示场景中所有对象，支持层级导航与选择 |
| 📷 **相机系统** | OrbitControls 轨道控制器，支持透视投影（Perspective）与正交投影（Orthographic）切换 |
| 💾 **场景存取** | JSON 格式导出/导入，完整保存场景状态（含相机位置与对象属性） |
| 🎭 **6 种材质预设** | Gold（黄金）、Chrome（铬合金）、Plastic（塑料）、Glass（玻璃）、Wood（木材）、Concrete（混凝土） |
| ↩️ **撤销/重做** | 完整的操作历史栈，支持 Ctrl+Z 撤销、Ctrl+Shift+Z / Ctrl+Y 重做 |
| 📋 **复制与删除** | Ctrl+D 快速复制选中对象，Delete/Backspace 删除 |
| 🌗 **深色/浅色主题** | 一键切换深色与浅色界面主题 |
| 📊 **FPS 计数器** | 实时显示帧率，方便性能监控 |
| 📐 **响应式布局** | 适配不同屏幕尺寸，灵活的面板布局 |
| 🧭 **网格与坐标轴辅助** | 场景内显示参考网格和 XYZ 坐标轴，辅助空间定位 |

---

### 🚀 快速开始

**环境要求：**

- 现代浏览器：Chrome 90+、Firefox 88+、Edge 90+、Safari 14+
- 无需安装任何其他软件

**使用步骤：**

```bash
# 方式一：克隆仓库
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# 直接在浏览器中打开
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

```bash
# 方式二：直接下载
# 下载 index.html 文件，用浏览器打开即可
```

```bash
# 方式三：使用本地服务器（可选，非必需）
# 如果你希望通过 HTTP 服务访问（例如需要加载本地资源）
python3 -m http.server 8080
# 然后访问 http://localhost:8080
```

> 提示：SceneForge 通过 CDN 加载 Three.js，首次打开需要网络连接。加载完成后，浏览器缓存可支持离线使用。

---

### 📖 详细使用指南

#### 键盘快捷键

| 快捷键 | 功能 |
|--------|------|
| `W` | 切换到平移模式（Translate） |
| `E` | 切换到旋转模式（Rotate） |
| `R` | 切换到缩放模式（Scale） |
| `F` | 聚焦到选中对象 |
| `Delete` / `Backspace` | 删除选中对象 |
| `Ctrl + D` | 复制选中对象 |
| `Ctrl + Z` | 撤销 |
| `Ctrl + Shift + Z` | 重做 |
| `Ctrl + Y` | 重做（备用） |

#### 工具栏使用

- **添加物体**：点击顶部工具栏的几何体按钮，即可在场景原点创建对应的基础几何体。
- **变换模式**：工具栏提供平移、旋转、缩放三个模式按钮，点击后切换对应的 3D Gizmo。也可以使用键盘快捷键 W/E/R 快速切换。
- **撤销/重做**：工具栏中的撤销和重做按钮对应操作历史栈。
- **保存/加载**：点击保存按钮导出 JSON 文件；点击加载按钮导入之前保存的场景文件。
- **主题切换**：工具栏右侧的主题按钮可在深色和浅色主题之间切换。

#### 材质预设使用

选中一个物体后，在右侧属性面板的「材质预设」区域点击预设按钮即可一键应用：

| 预设 | 效果 | 适用场景 |
|------|------|----------|
| Gold | 金色、高金属度、低粗糙度 | 金属装饰、奖杯 |
| Chrome | 银色、高金属度、极低粗糙度 | 反光表面、汽车外壳 |
| Plastic | 红色、无金属度、中等粗糙度 | 日常塑料制品 |
| Glass | 浅蓝色、半透明 | 玻璃器皿、窗户 |
| Wood | 棕色、高粗糙度 | 家具、木地板 |
| Concrete | 灰色、最高粗糙度 | 建筑表面、地面 |

#### 场景保存与加载

1. **保存场景**：点击工具栏的保存按钮（或使用菜单），SceneForge 会将当前场景导出为 `sceneforge_scene.json` 文件，包含所有对象的几何体类型、位置、旋转、缩放、材质属性以及相机状态。
2. **加载场景**：点击工具栏的加载按钮，选择之前保存的 JSON 文件，场景将完整恢复到保存时的状态。

#### 高效编辑技巧

- 使用 `F` 键快速聚焦到选中对象，避免手动拖拽相机寻找目标。
- 善用材质预设快速搭建场景氛围，再通过材质编辑器微调参数。
- 复制（Ctrl+D）+ 变换是快速创建重复元素（如围栏、柱阵）的高效方式。
- 场景层级面板可以帮助你在复杂场景中快速定位和选择特定对象。

---

### 💡 设计思路与迭代规划

#### 设计哲学

SceneForge 的设计遵循三个核心原则：

1. **零依赖优先**：整个编辑器打包在单个 HTML 文件中，Three.js 通过 CDN 引入。不使用任何构建工具（Webpack、Vite 等），不依赖 npm 生态。这意味着你可以通过邮件、U盘甚至即时通讯工具分享这个文件，接收者打开即可使用。

2. **浏览器优先**：充分利用现代浏览器的原生能力。WebGL 提供硬件加速的 3D 渲染，File API 支持本地文件读写，CSS Variables 实现主题系统。不依赖任何后端服务。

3. **简洁至上**：功能设计聚焦于 3D 场景编辑的核心需求——创建物体、调整变换、编辑材质、管理灯光。不追求大而全，而是把核心功能做到极致流畅。

#### 为什么选择 Three.js r128

- **稳定性**：r128 是 Three.js 较为成熟的版本，API 稳定，社区文档和示例资源丰富。
- **CDN 可用性**：cdnjs 和 jsdelivr 均提供 r128 的 CDN 托管，确保全球范围内的可靠访问。
- **兼容性**：r128 同时支持 ES Module 和传统 Script 标签引入方式，适合单文件架构。
- **体积适中**：核心库体积合理，加载速度快，适合浏览器端直接使用。

#### 未来规划

- [ ] **GLTF 模型导入/导出**：支持加载和导出标准 3D 模型格式
- [ ] **动画时间轴**：为对象添加关键帧动画，支持时间轴编辑
- [ ] **粒子系统**：内置粒子效果编辑器，支持火焰、烟雾、光效等
- [ ] **协同编辑**：基于 WebSocket 的多人实时协作编辑
- [ ] **插件系统**：开放插件 API，允许社区扩展自定义功能
- [ ] **纹理贴图编辑**：支持加载自定义纹理贴图
- [ ] **场景截图与录屏**：一键导出高清截图或录制视频

---

### 📦 打包与部署指南

SceneForge 是一个纯静态 HTML 文件，部署极其简单。

#### 直接部署

```bash
# 将 index.html 上传到任意静态文件服务器即可
# 例如使用 GitHub Pages：
# 1. 将文件推送到仓库的 main 分支
# 2. 在仓库 Settings -> Pages 中选择分支
# 3. 访问 https://yourusername.github.io/SceneForge/
```

#### 支持的托管平台

| 平台 | 部署方式 |
|------|----------|
| GitHub Pages | 推送到仓库，开启 Pages 服务 |
| Netlify | 拖拽文件到 Netlify Drop 或连接 Git 仓库 |
| Vercel | 连接 Git 仓库，自动部署 |
| Cloudflare Pages | 连接 Git 仓库，自动构建部署 |
| 任意静态服务器 | 直接放置 index.html |

#### Docker 部署（可选）

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
# 构建并运行
docker build -t sceneforge .
docker run -d -p 8080:80 sceneforge
# 访问 http://localhost:8080
```

---

### 🤝 贡献指南

我们欢迎并感谢所有形式的贡献！

#### 提交 Issue

- **Bug 报告**：请提供详细的复现步骤、期望行为和实际行为，并附上截图。
- **功能建议**：请清晰描述需求场景和期望的功能行为。
- 在 Issue 标题中使用前缀：`[Bug]`、`[Feature]`、`[Question]`。

#### 提交 Pull Request

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/your-feature-name`
3. 进行修改并在多个浏览器中测试
4. 使用 Conventional Commits 格式提交：
   - `feat: 添加新功能`
   - `fix: 修复 Bug`
   - `docs: 更新文档`
   - `refactor: 代码重构`
   - `style: 样式调整`
5. 推送到你的 Fork：`git push origin feature/your-feature-name`
6. 发起 Pull Request，描述变更内容

#### 开发环境搭建

```bash
# 克隆仓库
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# 用浏览器打开 index.html —— 不需要任何构建步骤！
# 修改代码后刷新浏览器即可看到效果
```

#### 代码规范

- 代码整洁，注释清晰
- 统一使用 2 空格缩进
- 变量命名语义化
- 在提交前务必在 Chrome、Firefox、Safari 中测试

---

### 📄 开源协议说明

SceneForge 基于 **MIT License** 开源。

> MIT License
>
> Copyright (c) 2026 SceneForge Contributors
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

**简要说明：** MIT 协议是一种宽松的开源协议。你可以自由地使用、复制、修改、合并、发布、分发、再授权和/或销售本软件，唯一的条件是保留版权声明和许可声明。本软件按「原样」提供，不提供任何形式的担保。

---

<a id="繁體中文"></a>

## 繁體中文

### 🎉 專案介紹

**SceneForge** 是一款輕量級的瀏覽器端 3D 場景編輯器，核心理念是「打開即用、零門檻創作」。你只需要下載一個 `index.html` 檔案，用瀏覽器開啟，就可以立刻開始建立 3D 場景——無須安裝任何建置工具、無須 `npm install`、無須啟動本地伺服器。

**解決的痛點：**

- 現有 3D 編輯器（如 Blender、Unity）安裝體積龐大、學習曲線陡峭，對於快速原型驗證和輕量級 3D 創作來說過於沉重。
- 基於 Web 的 3D 編輯工具大多依賴 Node.js 工具鏈和複雜的建置流程，開發者需要花費大量時間配置環境。
- 很多線上 3D 編輯器需要註冊帳號或依賴雲端服務，無法離線使用。

**差異化亮點：**

- **真正零依賴**：整個專案只有一個 HTML 檔案，Three.js 透過 CDN 載入，不需要任何本地依賴。
- **離線可用**：下載後即可在無網路環境下使用（CDN 資源快取後）。
- **自包含架構**：所有 HTML、CSS、JavaScript 程式碼集中在單一檔案中，方便分發和嵌入。
- **靈感來源**：受 Blender 的互動模式和 Unity 的場景層級面板啟發，力求在瀏覽器中還原專業 3D 編輯器的核心體驗，同時保持極致的簡潔。

---

### ✨ 核心特性

| 特性 | 說明 |
|------|------|
| 🧊 **8 種基礎幾何體** | Box（立方體）、Sphere（球體）、Cylinder（圓柱體）、Cone（圓錐體）、Torus（圓環）、Plane（平面）、TorusKnot（環面紐結）、Dodecahedron（十二面體） |
| 🖱️ **射線拾取選擇** | 點擊場景中的物體即可選中，支援精確的物件選取 |
| 🔧 **變換控制器** | 平移（W）、旋轉（E）、縮放（R），配備 3D Gizmo 視覺化操控手柄 |
| 🎨 **材質編輯器** | 顏色選擇器、金屬度（Metalness）、粗糙度（Roughness）滑桿、線框模式切換 |
| 💡 **燈光系統** | 環境光（Ambient）、平行光（Directional）、點光源（Point）、聚光燈（Spot），支援顏色與強度調節 |
| 📂 **場景層級面板** | 樹狀檢視展示場景中所有物件，支援層級導航與選擇 |
| 📷 **相機系統** | OrbitControls 軌道控制器，支援透視投影（Perspective）與正交投影（Orthographic）切換 |
| 💾 **場景存取** | JSON 格式匯出/匯入，完整儲存場景狀態（含相機位置與物件屬性） |
| 🎭 **6 種材質預設** | Gold（黃金）、Chrome（鉻合金）、Plastic（塑膠）、Glass（玻璃）、Wood（木材）、Concrete（混凝土） |
| ↩️ **撤銷/重做** | 完整的操作歷史棧，支援 Ctrl+Z 撤銷、Ctrl+Shift+Z / Ctrl+Y 重做 |
| 📋 **複製與刪除** | Ctrl+D 快速複製選中物件，Delete/Backspace 刪除 |
| 🌗 **深色/淺色主題** | 一鍵切換深色與淺色介面主題 |
| 📊 **FPS 計數器** | 即時顯示幀率，方便效能監控 |
| 📐 **響應式佈局** | 適配不同螢幕尺寸，靈活的面板佈局 |
| 🧭 **網格與座標軸輔助** | 場景內顯示參考網格和 XYZ 座標軸，輔助空間定位 |

---

### 🚀 快速開始

**環境需求：**

- 現代瀏覽器：Chrome 90+、Firefox 88+、Edge 90+、Safari 14+
- 無須安裝任何其他軟體

**使用步驟：**

```bash
# 方式一：克隆倉庫
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# 直接在瀏覽器中開啟
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

```bash
# 方式二：直接下載
# 下載 index.html 檔案，用瀏覽器開啟即可
```

```bash
# 方式三：使用本地伺服器（可選，非必需）
# 如果你希望透過 HTTP 服務存取（例如需要載入本地資源）
python3 -m http.server 8080
# 然後存取 http://localhost:8080
```

> 提示：SceneForge 透過 CDN 載入 Three.js，首次開啟需要網路連線。載入完成後，瀏覽器快取可支援離線使用。

---

### 📖 詳細使用指南

#### 鍵盤快捷鍵

| 快捷鍵 | 功能 |
|--------|------|
| `W` | 切換到平移模式（Translate） |
| `E` | 切換到旋轉模式（Rotate） |
| `R` | 切換到縮放模式（Scale） |
| `F` | 聚焦到選中物件 |
| `Delete` / `Backspace` | 刪除選中物件 |
| `Ctrl + D` | 複製選中物件 |
| `Ctrl + Z` | 撤銷 |
| `Ctrl + Shift + Z` | 重做 |
| `Ctrl + Y` | 重做（備用） |

#### 工具列使用

- **新增物體**：點擊頂部工具列的幾何體按鈕，即可在場景原點建立對應的基礎幾何體。
- **變換模式**：工具列提供平移、旋轉、縮放三個模式按鈕，點擊後切換對應的 3D Gizmo。也可以使用鍵盤快捷鍵 W/E/R 快速切換。
- **撤銷/重做**：工具列中的撤銷和重做按鈕對應操作歷史棧。
- **儲存/載入**：點擊儲存按鈕匯出 JSON 檔案；點擊載入按鈕匯入之前儲存的場景檔案。
- **主題切換**：工具列右側的主題按鈕可在深色和淺色主題之間切換。

#### 材質預設使用

選中一個物體後，在右側屬性面板的「材質預設」區域點擊預設按鈕即可一鍵套用：

| 預設 | 效果 | 適用場景 |
|------|------|----------|
| Gold | 金色、高金屬度、低粗糙度 | 金屬裝飾、獎盃 |
| Chrome | 銀色、高金屬度、極低粗糙度 | 反光表面、汽車外殼 |
| Plastic | 紅色、無金屬度、中等粗糙度 | 日常塑膠製品 |
| Glass | 淺藍色、半透明 | 玻璃器皿、窗戶 |
| Wood | 棕色、高粗糙度 | 家具、木地板 |
| Concrete | 灰色、最高粗糙度 | 建築表面、地面 |

#### 場景儲存與載入

1. **儲存場景**：點擊工具列的儲存按鈕（或使用選單），SceneForge 會將當前場景匯出為 `sceneforge_scene.json` 檔案，包含所有物件的幾何體類型、位置、旋轉、縮放、材質屬性以及相機狀態。
2. **載入場景**：點擊工具列的載入按鈕，選擇之前儲存的 JSON 檔案，場景將完整恢復到儲存時的狀態。

#### 高效編輯技巧

- 使用 `F` 鍵快速聚焦到選中物件，避免手動拖曳相機尋找目標。
- 善用材質預設快速搭建場景氛圍，再透過材質編輯器微調參數。
- 複製（Ctrl+D）+ 變換是快速建立重複元素（如圍欄、柱陣）的高效方式。
- 場景層級面板可以幫助你在複雜場景中快速定位和選擇特定物件。

---

### 💡 設計思路與迭代規劃

#### 設計哲學

SceneForge 的設計遵循三個核心原則：

1. **零依賴優先**：整個編輯器打包在單個 HTML 檔案中，Three.js 透過 CDN 引入。不使用任何建置工具（Webpack、Vite 等），不依賴 npm 生態。這意味著你可以透過郵件、隨身碟甚至即時通訊工具分享這個檔案，接收者開啟即可使用。

2. **瀏覽器優先**：充分利用現代瀏覽器的原生能力。WebGL 提供硬體加速的 3D 渲染，File API 支援本地檔案讀寫，CSS Variables 實現主題系統。不依賴任何後端服務。

3. **簡潔至上**：功能設計聚焦於 3D 場景編輯的核心需求——建立物體、調整變換、編輯材質、管理燈光。不追求大而全，而是把核心功能做到極致流暢。

#### 為什麼選擇 Three.js r128

- **穩定性**：r128 是 Three.js 較為成熟的版本，API 穩定，社群文件和範例資源豐富。
- **CDN 可用性**：cdnjs 和 jsdelivr 均提供 r128 的 CDN 託管，確保全球範圍內的可靠存取。
- **相容性**：r128 同時支援 ES Module 和傳統 Script 標籤引入方式，適合單檔案架構。
- **體積適中**：核心庫體積合理，載入速度快，適合瀏覽器端直接使用。

#### 未來規劃

- [ ] **GLTF 模型匯入/匯出**：支援載入和匯出標準 3D 模型格式
- [ ] **動畫時間軸**：為物件添加關鍵幀動畫，支援時間軸編輯
- [ ] **粒子系統**：內建粒子效果編輯器，支援火焰、煙霧、光效等
- [ ] **協同編輯**：基於 WebSocket 的多人即時協作編輯
- [ ] **外掛系統**：開放外掛 API，允許社群擴展自訂功能
- [ ] **紋理貼圖編輯**：支援載入自訂紋理貼圖
- [ ] **場景截圖與錄屏**：一鍵匯出高畫質截圖或錄製影片

---

### 📦 打包與部署指南

SceneForge 是一個純靜態 HTML 檔案，部署極其簡單。

#### 直接部署

```bash
# 將 index.html 上傳到任意靜態檔案伺服器即可
# 例如使用 GitHub Pages：
# 1. 將檔案推送到倉庫的 main 分支
# 2. 在倉庫 Settings -> Pages 中選擇分支
# 3. 存取 https://yourusername.github.io/SceneForge/
```

#### 支援的託管平台

| 平台 | 部署方式 |
|------|----------|
| GitHub Pages | 推送到倉庫，開啟 Pages 服務 |
| Netlify | 拖曳檔案到 Netlify Drop 或連接 Git 倉庫 |
| Vercel | 連接 Git 倉庫，自動部署 |
| Cloudflare Pages | 連接 Git 倉庫，自動建置部署 |
| 任意靜態伺服器 | 直接放置 index.html |

#### Docker 部署（可選）

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
# 建置並執行
docker build -t sceneforge .
docker run -d -p 8080:80 sceneforge
# 存取 http://localhost:8080
```

---

### 🤝 貢獻指南

我們歡迎並感謝所有形式的貢獻！

#### 提交 Issue

- **Bug 回報**：請提供詳細的重現步驟、期望行為和實際行為，並附上截圖。
- **功能建議**：請清晰描述需求場景和期望的功能行為。
- 在 Issue 標題中使用前綴：`[Bug]`、`[Feature]`、`[Question]`。

#### 提交 Pull Request

1. Fork 本倉庫
2. 建立功能分支：`git checkout -b feature/your-feature-name`
3. 進行修改並在多個瀏覽器中測試
4. 使用 Conventional Commits 格式提交：
   - `feat: 新增新功能`
   - `fix: 修復 Bug`
   - `docs: 更新文件`
   - `refactor: 程式碼重構`
   - `style: 樣式調整`
5. 推送到你的 Fork：`git push origin feature/your-feature-name`
6. 發起 Pull Request，描述變更內容

#### 開發環境搭建

```bash
# 克隆倉庫
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# 用瀏覽器開啟 index.html —— 不需要任何建置步驟！
# 修改程式碼後重新整理瀏覽器即可看到效果
```

#### 程式碼規範

- 程式碼整潔，註解清晰
- 統一使用 2 空格縮排
- 變數命名語義化
- 在提交前務必在 Chrome、Firefox、Safari 中測試

---

### 📄 開源協議說明

SceneForge 基於 **MIT License** 開源。

> MIT License
>
> Copyright (c) 2026 SceneForge Contributors
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

**簡要說明：** MIT 協議是一種寬鬆的開源協議。你可以自由地使用、複製、修改、合併、發布、分發、再授權和/或銷售本軟體，唯一的條件是保留版權聲明和許可聲明。本軟體按「原樣」提供，不提供任何形式的擔保。

---

<a id="english"></a>

## English

### 🎉 Project Introduction

**SceneForge** is a lightweight, browser-based 3D scene editor built around the philosophy of "open and create." Simply download a single `index.html` file, open it in your browser, and start building 3D scenes immediately -- no build tools, no `npm install`, no local server required.

**Pain Points Solved:**

- Existing 3D editors (such as Blender and Unity) have large installation footprints and steep learning curves, making them overkill for rapid prototyping and lightweight 3D creation.
- Web-based 3D editing tools typically depend on Node.js toolchains and complex build pipelines, requiring significant setup time.
- Many online 3D editors require account registration or depend on cloud services, making offline usage impossible.

**Differentiation Highlights:**

- **Truly Zero Dependencies**: The entire project is a single HTML file. Three.js is loaded via CDN, with no local dependencies whatsoever.
- **Offline Capable**: Once CDN resources are cached by the browser, SceneForge works without an internet connection.
- **Self-Contained Architecture**: All HTML, CSS, and JavaScript code lives in one file, making distribution and embedding effortless.
- **Inspiration**: Inspired by Blender's interaction model and Unity's scene hierarchy panel, SceneForge aims to recreate the core experience of professional 3D editors in the browser while maintaining radical simplicity.

---

### ✨ Core Features

| Feature | Description |
|---------|-------------|
| 🧊 **8 Primitive Types** | Box, Sphere, Cylinder, Cone, Torus, Plane, TorusKnot, Dodecahedron |
| 🖱️ **Raycasting Selection** | Click any object in the scene to select it with precise ray-based picking |
| 🔧 **Transform Controls** | Translate (W), Rotate (E), Scale (R) with interactive 3D gizmo handles |
| 🎨 **Material Editor** | Color picker, metalness and roughness sliders, wireframe toggle |
| 💡 **Light System** | Ambient, Directional, Point, and Spot lights with color and intensity controls |
| 📂 **Scene Hierarchy Panel** | Tree view displaying all scene objects with hierarchical navigation and selection |
| 📷 **Camera System** | OrbitControls with Perspective/Orthographic projection toggle |
| 💾 **Scene Save/Load** | JSON export/import preserving all object properties and camera state |
| 🎭 **6 Material Presets** | Gold, Chrome, Plastic, Glass, Wood, Concrete |
| ↩️ **Undo/Redo** | Full operation history stack with Ctrl+Z / Ctrl+Shift+Z / Ctrl+Y support |
| 📋 **Duplicate & Delete** | Ctrl+D to duplicate, Delete/Backspace to remove selected objects |
| 🌗 **Dark/Light Theme** | One-click toggle between dark and light interface themes |
| 📊 **FPS Counter** | Real-time frame rate display for performance monitoring |
| 📐 **Responsive Layout** | Adaptive panel layout that works across different screen sizes |
| 🧭 **Grid & Axis Helpers** | Reference grid and XYZ axis indicators for spatial orientation |

---

### 🚀 Quick Start

**Requirements:**

- A modern browser: Chrome 90+, Firefox 88+, Edge 90+, Safari 14+
- No additional software needed

**Steps:**

```bash
# Option 1: Clone the repository
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# Open in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

```bash
# Option 2: Direct download
# Download the index.html file and open it in your browser
```

```bash
# Option 3: Use a local server (optional, not required)
# Only needed if you want to serve via HTTP
python3 -m http.server 8080
# Then visit http://localhost:8080
```

> Note: SceneForge loads Three.js from a CDN, so an internet connection is required on first load. After that, the browser cache enables offline usage.

---

### 📖 User Guide

#### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `W` | Switch to Translate mode |
| `E` | Switch to Rotate mode |
| `R` | Switch to Scale mode |
| `F` | Focus on selected object |
| `Delete` / `Backspace` | Delete selected object |
| `Ctrl + D` | Duplicate selected object |
| `Ctrl + Z` | Undo |
| `Ctrl + Shift + Z` | Redo |
| `Ctrl + Y` | Redo (alternative) |

#### Toolbar Usage

- **Add Objects**: Click any geometry button in the top toolbar to create the corresponding primitive at the scene origin.
- **Transform Modes**: The toolbar provides Translate, Rotate, and Scale mode buttons. Clicking one activates the corresponding 3D gizmo. You can also use keyboard shortcuts W/E/R for quick switching.
- **Undo/Redo**: The undo and redo buttons in the toolbar correspond to the operation history stack.
- **Save/Load**: Click the save button to export a JSON file; click the load button to import a previously saved scene file.
- **Theme Toggle**: The theme button on the right side of the toolbar switches between dark and light themes.

#### Material Presets

With an object selected, click any preset button in the "Material Presets" section of the right-hand properties panel:

| Preset | Effect | Use Case |
|--------|--------|----------|
| Gold | Golden, high metalness, low roughness | Metal decorations, trophies |
| Chrome | Silver, high metalness, very low roughness | Reflective surfaces, car bodies |
| Plastic | Red, no metalness, medium roughness | Everyday plastic items |
| Glass | Light blue, semi-transparent | Glassware, windows |
| Wood | Brown, high roughness | Furniture, wooden floors |
| Concrete | Gray, maximum roughness | Architectural surfaces, ground planes |

#### Scene Save/Load Workflow

1. **Save a Scene**: Click the save button in the toolbar. SceneForge exports the current scene as a `sceneforge_scene.json` file containing all object geometry types, positions, rotations, scales, material properties, and camera state.
2. **Load a Scene**: Click the load button in the toolbar and select a previously saved JSON file. The scene will be fully restored to its saved state.

#### Tips for Efficient Editing

- Use the `F` key to quickly focus on a selected object instead of manually navigating the camera.
- Start with material presets to quickly establish scene atmosphere, then fine-tune parameters in the material editor.
- Combine Duplicate (Ctrl+D) with transform adjustments to efficiently create repeated elements like fences or column arrays.
- Use the scene hierarchy panel to quickly locate and select specific objects in complex scenes.

---

### 💡 Design & Roadmap

#### Design Philosophy

SceneForge is built on three core principles:

1. **Zero Dependencies First**: The entire editor is packaged in a single HTML file with Three.js loaded via CDN. No build tools (Webpack, Vite, etc.) and no npm ecosystem dependencies. This means you can share the file via email, USB drive, or even a messaging app -- the recipient simply opens it and starts creating.

2. **Browser First**: We leverage the full capabilities of modern browsers. WebGL provides hardware-accelerated 3D rendering, the File API enables local file read/write, and CSS Variables power the theming system. No backend services required.

3. **Simplicity Above All**: Feature design focuses on the core needs of 3D scene editing -- creating objects, adjusting transforms, editing materials, and managing lights. Rather than trying to be everything to everyone, we aim to make the essential features exceptionally fluid.

#### Why Three.js r128

- **Stability**: r128 is a mature release of Three.js with a stable API and extensive community documentation and examples.
- **CDN Availability**: Both cdnjs and jsdelivr host r128, ensuring reliable access worldwide.
- **Compatibility**: r128 supports both ES Module and traditional script tag imports, making it ideal for a single-file architecture.
- **Size**: The core library has a reasonable footprint with fast load times, suitable for direct browser use.

#### Future Plans

- [ ] **GLTF Import/Export**: Support for loading and exporting the standard 3D model format
- [ ] **Animation Timeline**: Keyframe animation for objects with a timeline editor
- [ ] **Particle System**: Built-in particle effect editor for fire, smoke, light effects, and more
- [ ] **Collaborative Editing**: Real-time multi-user collaboration via WebSocket
- [ ] **Plugin System**: Open plugin API allowing the community to extend functionality
- [ ] **Texture Map Editing**: Support for loading custom texture maps
- [ ] **Scene Screenshots & Recording**: One-click export of high-resolution screenshots or video recordings

---

### 📦 Deployment

SceneForge is a single static HTML file, making deployment straightforward.

#### Direct Deployment

```bash
# Upload index.html to any static file server
# For example, using GitHub Pages:
# 1. Push the file to the main branch of your repository
# 2. Go to Settings -> Pages and select the branch
# 3. Visit https://yourusername.github.io/SceneForge/
```

#### Supported Hosting Platforms

| Platform | Deployment Method |
|----------|-------------------|
| GitHub Pages | Push to repository, enable Pages |
| Netlify | Drag and drop to Netlify Drop or connect Git repository |
| Vercel | Connect Git repository, auto-deploy |
| Cloudflare Pages | Connect Git repository, auto-build and deploy |
| Any Static Server | Simply place index.html in the serving directory |

#### Docker Deployment (Optional)

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

```bash
# Build and run
docker build -t sceneforge .
docker run -d -p 8080:80 sceneforge
# Visit http://localhost:8080
```

---

### 🤝 Contributing

We welcome and appreciate contributions of all kinds!

#### Reporting Issues

- **Bug Reports**: Provide detailed reproduction steps, expected behavior, and actual behavior. Include screenshots when applicable.
- **Feature Requests**: Clearly describe the use case and the desired functionality.
- Use prefixes in issue titles: `[Bug]`, `[Feature]`, `[Question]`.

#### Submitting Pull Requests

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes and test across multiple browsers
4. Commit using Conventional Commits format:
   - `feat: add new feature`
   - `fix: resolve bug`
   - `docs: update documentation`
   - `refactor: code refactoring`
   - `style: styling adjustments`
5. Push to your fork: `git push origin feature/your-feature-name`
6. Open a Pull Request with a description of the changes

#### Development Setup

```bash
# Clone the repository
git clone https://github.com/gitstq/SceneForge.git
cd SceneForge

# Open index.html in your browser -- no build step needed!
# Edit the code and refresh the browser to see changes
```

#### Code Style

- Clean, well-commented code
- Consistent 2-space indentation
- Meaningful variable names
- Always test in Chrome, Firefox, and Safari before submitting

---

### 📄 License

SceneForge is released under the **MIT License**.

> MIT License
>
> Copyright (c) 2026 SceneForge Contributors
>
> Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

**Summary**: The MIT License is a permissive open-source license. You are free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell this software. The only requirement is to preserve the copyright notice and license disclaimer. The software is provided "as is" without any warranties of any kind.
