# TitleChanger-Next 2.0.3+ 功能指南

## 概述
TitleChanger-Next 2.0.3版本引入了多项新功能，帮助模组包创作者提升用户体验。通过在配置文件夹中添加`resource_settings.json5`文件，您可以启用更新检查和欢迎屏幕等功能。

## 功能配置

### 基础配置
在`titlechanger`文件夹(位于config目录下)中创建`resource_settings.json5`文件，内容示例如下：

```json5
{
	"modpackName": "您的模组包名称",
	"modpackVersion": "1.0.0",
	"checkUpdates": true,
	"modrinthProjectId": "您的Modrinth项目ID",
	"enableWelcomeScreen": true
}
```

### 可用变量
- `%modpackName%` - 模组包名称
- `%modpackVersion%` - 模组包版本
- 这些变量可在窗口标题和欢迎文本中使用

## 功能介绍

### 1. 更新检查器
![更新提示截图](https://github.com/user-attachments/assets/b0a41ac0-f14f-4719-853e-224021601b16)

**配置选项:**
- `checkUpdates`: 启用/禁用更新检查(仅Modrinth平台)
- `modrinthProjectId`: 必须填写您的Modrinth项目ID

**功能特点:**
- 当检测到新版本时显示更新提示
- 用户可选择"是"、"否"或"不再显示"

### 2. 欢迎屏幕
![欢迎屏幕截图](https://github.com/user-attachments/assets/93ea66c6-d585-4ceb-9814-235b92cbad0e)

**配置选项:**
- `enableWelcomeScreen`: 启用/禁用欢迎屏幕

**欢迎文本功能:**
- 文件位置: `./config/titlechanger/welcome/welcome_screen.txt`
- 支持多语言(如`welcome_text_zh_CN.txt`对应简体中文)
- 丰富的文本格式化选项

## 欢迎文本格式指南

### 基本结构
```
[TITLE] 欢迎标题
这里是欢迎文本内容...
```

### 文本格式化
支持Minecraft样式颜色代码:
- `&a绿色文本` - 显示绿色文字
- `&l粗体文本` - 显示粗体
- `&n下划线文本` - 添加下划线
- 可组合使用: `&a&l绿色粗体`

完整颜色代码:
- `&0`黑色 `&1`深蓝 `&2`深绿 `&3`深青 `&4`深红
- `&5`紫色 `&6`金色 `&7`灰色 `&8`深灰
- `&9`蓝色 `&a`绿色 `&b`青色 `&c`红色
- `&d`粉红 `&e`黄色 `&f`白色

### 标题分级
```
[h1] 一级标题
[h2] 二级标题
[h3] 三级标题
```

### 链接功能
- 直接URL: `https://modrinth.com/mod/titlechanger-next`
- 可点击文本: `<点击这里;https://modrinth.com/mod/titlechanger-next>`
- 打开文件夹: `<这里;file://config/titlechanger/welcome>`

## 最佳实践建议

1. **保持更新检查开启**：帮助用户获取最新版本
2. **设计友好的欢迎文本**：
   - 包含模组包基本信息
   - 添加重要链接(如问题反馈渠道)
   - 使用标题分级提高可读性
3. **考虑多语言支持**：为国际用户提供本地化版本
4. **适度使用颜色**：避免过度使用影响可读性

通过合理配置这些功能，您可以显著提升模组包的用户体验和专业度。