# botface

## 中文

### 下载
- **直接下载完整头像包（推荐，含 197 张真实 JPG + `preview.html`）**：[botface-1.0.2-avatars.zip](https://github.com/phphe/botface/releases/download/v1.0.2/botface-1.0.2-avatars.zip)（解压后即可离线使用，无需 Git LFS）。
- Release 页面：[github.com/phphe/botface/releases](https://github.com/phphe/botface/releases)。
- 注意：GitHub 自动生成的 `Source code (zip)` 中 JPG 仅为 Git LFS 指针文本，**不含真实图片**，请下载上方完整头像包；或使用 Git 克隆（本机已装 `git-lfs` 时会自动拉取真图）：`git clone https://github.com/phphe/botface.git`。

### 用途
为群聊机器人区分身份准备的 AI 生成人物头像合集（日漫、国漫、LLM 娘、布袋戏等风格）。所有角色均为 AI 原创生成，画风仅作风格参考，非任何原作官方素材；设计上强调在 **50×50 像素**小尺寸下仍有辨识度（高对比纯色背景、鲜明的发型/冠饰剪影与配色差异）。

### 预览
- 直接用浏览器打开根目录的 `preview.html`；或运行 `python3 -m http.server 8000` 后访问 `http://localhost:8000/preview.html`。
- 页面按分组显示（标题只显示目录名），鼠标悬停图片可查看根目录相对路径（`title`）。
- 顶部按钮 `200px` / `100px` / `75px` / `50px` / `40px` 可一键切换所有图片显示宽度，默认 `50px`。

### 尺寸与命名
- 格式尺寸：**256×256 JPG**（压缩），使用 **Git LFS** 存储。
- 两层路径：`./<风格目录>/<编号>-<性别>.jpg`。编号为 **3 位数字**：首位 `0` 代表女性、`1` 代表男性，后两位为序号（同目录同性别内从 `01` 开始递增）；性别为 `female` 或 `male`。例如 `./naruto/001-female.jpg`（女性第 1 张）、`./naruto/101-male.jpg`（男性第 1 张）。
- 儿童版放在独立目录 `llm-kid`，文件名在性别后加 `-kid` 后缀，例如 `./llm-kid/001-female-kid.jpg`。

### 风格目录（共 197 张）
| 目录 | 风格 | 数量（女 / 男） |
|---|---|---|
| `naruto` | 火影忍者风 | 34（24 / 10） |
| `aot` | 进击的巨人风 | 17（8 / 9） |
| `jjk` | 咒术回战风 | 18（7 / 11） |
| `fanren` | 凡人修仙传（修仙国漫）风 | 14（9 / 5） |
| `wushan` | 雾山五行风为主（含少量原创 bot 拟人头像） | 34（22 / 12） |
| `qinshi` | 秦时明月风 | 17（9 / 8） |
| `llm` | 原创 LLM / AI 助手拟人娘 | 18（18 / 0） |
| `llm-kid` | 原创 LLM / AI 助手拟人娘（`-kid` 儿童版） | 18（18 / 0） |
| `pili` | 霹雳布袋戏偶风 | 27（18 / 9） |

### 许可与免责
- 协议：**CC BY-NC 4.0**（Creative Commons Attribution-NonCommercial 4.0 International，全文见 `LICENSE`）。在署名前提下可自由分享、修改，但**仅限非商业用途**。
- AI 生成与免责：图片全部由 AI 生成，与任何动漫/游戏官方或原作角色无隶属或授权关系。素材按“现状”（AS IS）提供，**不保证商用可用性、不保证不存在第三方著作权/商标/角色权益争议**；协议亦禁止未经许可的商业使用。如需商业使用，请自行取得相应授权并自担风险，作者不承担任何使用责任。

---

## English

### Download
- **Direct download — full avatar bundle (recommended, 197 real JPGs + `preview.html`)**: [botface-1.0.2-avatars.zip](https://github.com/phphe/botface/releases/download/v1.0.2/botface-1.0.2-avatars.zip) (ready to use offline, no Git LFS required).
- Releases page: [github.com/phphe/botface/releases](https://github.com/phphe/botface/releases).
- Note: the auto-generated `Source code (zip)` contains Git LFS pointer text files instead of images — use the full avatar bundle above, or clone the repo (`git clone https://github.com/phphe/botface.git`, with `git-lfs` installed to fetch the actual images automatically).

### About
AI-generated character avatars (anime, donghua, LLM-persona and glove-puppetry styles) designed to help tell group-chat bots apart. Every character is an original AI generation referencing general art styles only — not official or canon artwork. Focused on legibility at **50×50 px** via high-contrast solid backgrounds and distinct silhouettes/palettes.

### Preview
- Open `preview.html` in any browser, or run `python3 -m http.server 8000` and visit `http://localhost:8000/preview.html`.
- Images are grouped by directory name (headings show directory names only). Hovering an image shows its root-relative path (`title`).
- Buttons `200px` / `100px` / `75px` / `50px` / `40px` at the top switch the display size of all images; default is `50px`.

### Size & Naming
- Format: **256×256 JPG** (compressed), tracked with **Git LFS**.
- Two-level paths: `./<style>/<code>-<gender>.jpg`. `<code>` is a **3-digit number**: leading digit `0` = female, `1` = male; last two digits are the sequential index (starting at `01` per directory and gender); `<gender>` is `female` or `male`. E.g. `./naruto/001-female.jpg` (female #1) and `./naruto/101-male.jpg` (male #1).
- Child versions live in `llm-kid` and append `-kid` after gender, e.g. `./llm-kid/001-female-kid.jpg`.

### Style Directories (197 images total)
| Directory | Style | Count (Female / Male) |
|---|---|---|
| `naruto` | Naruto-inspired | 34 (24 / 10) |
| `aot` | Attack on Titan-inspired | 17 (8 / 9) |
| `jjk` | Jujutsu Kaisen-inspired | 18 (7 / 11) |
| `fanren` | Mortal cultivation donghua-inspired (Fanren) | 14 (9 / 5) |
| `wushan` | Mostly Wushan Five Elements-inspired (+ a few original bot personas) | 34 (22 / 12) |
| `qinshi` | The Legend of Qin-inspired | 17 (9 / 8) |
| `llm` | Original LLM / AI-assistant personas | 18 (18 / 0) |
| `llm-kid` | Original LLM / AI-assistant personas (`-kid` child versions) | 18 (18 / 0) |
| `pili` | Pili glove-puppetry style | 27 (18 / 9) |

### License & Disclaimer
- License: **CC BY-NC 4.0** (Creative Commons Attribution-NonCommercial 4.0 International, full text in `LICENSE`). Sharing and adaptation are allowed with attribution for **non-commercial purposes only**.
- AI-generated & no warranty: all images are AI-generated and are not affiliated with or endorsed by any anime/game publisher. Provided **AS IS**: **no warranty of commercial usability, non-infringement, or clearance of third-party copyright/trademark/character rights**. Commercial use is restricted by the license and not guaranteed by the author — obtain any required permissions and use at your own risk.
