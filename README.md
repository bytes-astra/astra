# astra

基于 Kettu Marketplace 主题「Claude Desktop」（id `claude-desktop`，v1.5.9，MIT）定制的第 2 版主题包，`kettuTheme: 2`。主题名 `Astra`，id `astra`。

## 相对原版改了什么

- **整体气质**：冷中性色底面（light `#FBFBFC` / dark `#16181B`），去掉原版的暖陶土色。
- **强调色**：换成低饱和石板蓝（light `#3F6B9E` / dark `#7FA6D0`），`attention`、`send`、`switch-on`、`control-on`、`tab-indicator` 等统一到同一色系。
- **字体**：UI、正文、标题、代码全部用系统字体（`fonts` 四个角色都是 `system`：macOS 上是 SF / SF Mono，中文落到苹方），样式表不再覆盖字体。
- **形状与密度**：圆角整体收一档（`composer-radius` 16 → 14、`radius-card` 12 → 10、`radius-tile` 10 → 8、`subagent-radius` 10 → 8），行高与标题比例略收紧，密度不变。
- **样式表**：只保留布局与表面细节（start page、composer、sidebar、markdown、动效），去掉用量快照图、Claude 星标图标、以及把读数挪到模型按钮旁的 `anchor-scope` 逻辑；包内不含 `assets/`。
- **侧边栏材质**：`window.material: "sidebar"` + `opacity: 0.7`。macOS 上是 vibrancy sidebar（系统开启「减少透明度」时自动回退为不透明），Windows 走 mica，Linux 不支持；内容区仍是实色。`theme.css` 把停靠状态的侧边栏自己的背景设为透明，只留底板那一层，所以侧边栏透出约 30%（= 1 − `opacity`），底板和框架缝隙同样是 30%。折叠后悬浮展开（peek）或窄窗口抽屉（drawer）时侧边栏盖在主区域上，此时侧边栏直接使用 `--bg-desk` 着色（90% 不透明度，略深于停靠侧边栏），同时保留少量窗口材质透出。代价：桌面颜色很深或很浅时，侧边栏次要文字的对比度会低于 4.5（Kettu 自带校验不检查这一点）；想要更稳可以调高「侧边栏不透明度」。
- **可调项**：`options` 里有一个 `range` 选项「侧边栏不透明度」（`target: "window.opacity"`，0.5–1，步长 0.05，默认 0.7），会出现在主题页的「个性化覆盖」里。
- **对比度**：`diff-add` / `diff-del` 等改为实色底（原版把它们写成饱和实色，会触发 Kettu 的「对比度不足」提示），并补上 `on-fill`、`diff-mod`、`diff-gone`；`bg-hover`、`primary-from`、`diff-*` 全部改成实色，这样在材质透出的最坏情况（桌面纯黑 / 纯白）下文字对比度仍达标。

## 安装

设置 › 外观 › 主题 › 安装文件夹…，选择本目录；或把整个目录打包成 `.zip` 后用「安装文件…」。

## 许可

沿用原主题的 MIT 许可。
