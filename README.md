# UpyunFile - Typecho 又拍云存储插件

[![Version](https://img.shields.io/badge/version-1.2-blue.svg)](https://github.com/yourusername/UpyunFile)
[![Typecho](https://img.shields.io/badge/typecho-1.3.0+-green.svg)](https://typecho.org)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

将 Typecho 附件上传到又拍云（UpYun）对象存储的插件，支持 CDN 加速和图片处理。

## 📦 功能特性

- ☁️ **又拍云存储** - 支持将附件上传到又拍云对象存储
- 📁 **自定义路径** - 默认使用 `/files/年/月/文件名` 结构，可自定义
- 🖼️ **图片处理** - 支持又拍云图片处理和缩略图生成
- 🔒 **Token 防盗链** - 支持又拍云 Token 防盗链功能
- 🔗 **链接替换** - 自动将文章中的本地图片链接替换为 CDN 链接
- ✅ **版本兼容** - 支持 Typecho 1.3.0+ 版本，向后兼容 1.1+
- 🛡️ **资源安全** - 修复文件句柄资源泄漏风险

## 🚀 安装方法

### 系统要求

- Typecho 1.1+ 版本（推荐 1.3.0+）
- PHP 7.0+ 运行环境
- 有效的又拍云服务账号

### 安装步骤

1. 下载本插件，解压后将文件夹重命名为 `UpyunFile`
2. 将插件上传到 Typecho 的 `/usr/plugins/` 目录下
3. 登录 Typecho 后台，进入「控制台」->「插件」
4. 找到 `UpyunFile`，点击「启用」
5. 进入插件设置页面，配置相关参数

## ⚙️ 配置说明

### 基本配置

| 配置项       | 说明                                                 | 示例                        |
| ------------ | ---------------------------------------------------- | --------------------------- |
| 图片链接修改 | 开启后会将文章中的图片链接修改为又拍云 CDN 链接      | 建议开启                    |
| 绑定域名     | 又拍云服务绑定的域名，以 http(s):// 开头，结尾不加 / | `https://cdn.example.com` |
| 自定义路径   | 文件上传的基础路径，默认为 `/files`                | `/files`                  |
| 服务名称     | 又拍云服务名称                                       | `mybucket`                |
| 操作员       | 又拍云操作员账号                                     | `operator`                |
| 密码         | 又拍云操作员密码                                     | `password`                |

### 高级配置（可选）

**又拍云图片处理**

需要在又拍云控制台创建缩略图版本，然后将版本名称填入插件配置。

- **缩略图版本名称** - 如 `thumb`、`small` 等
- **转码输出格式** - 如 `jpg`、`png`、`webp`

⚠️ **注意**：带有 `_nothumb` 后缀的图片不会被处理（如 `example_nothumb.png`）

**Token 防盗链**

1. 在又拍云控制台启用 Token 防盗链功能
2. 将密钥填入插件配置
3. 设置签名过期时间（单位：秒）

## 📋 版本历史

### v1.2 (2026-04-02)

**🐛 修复**

- 修复 Typecho 1.3.0 兼容性问题
- 修复后台文件管理 URL 不完整问题
- 修复文件句柄资源泄漏风险

**✨ 优化**

- 简化目录结构配置，移除模式选择
- 自定义路径默认值改为 `/files`
- 完善代码注释，提升可维护性

### v1.1 (2026-01-09)

- ✅ 新增自定义目录结构功能
- ✅ 优化后台配置界面用户体验

## 🔧 使用指南

### 上传文件

1. 在文章编辑页面，点击「附件」按钮
2. 选择要上传的文件，或拖拽文件到上传区域
3. 等待上传完成，文件会自动上传到又拍云存储
4. 上传成功后，会显示文件的 CDN 链接

### 图片处理

1. 在又拍云控制台创建缩略图版本
2. 在插件设置中填写缩略图版本名称
3. 上传图片时，插件会自动处理图片
4. 带有 `_nothumb` 后缀的图片不会被处理

### 链接替换

1. 开启「图片链接修改」选项
2. 插件会自动将文章中的本地图片链接替换为 CDN 链接
3. 支持批量替换历史文章中的图片链接

## 🆘 常见问题

### Q: 升级 Typecho 1.3.0 后插件报错？

**A:** 请升级到 v1.2 版本，该版本已修复 Typecho 1.3.0 兼容性问题。

### Q: 文件 URL 只显示域名，没有文件路径？

**A:** 这是 Typecho 1.3.0 兼容性问题，v1.2 版本已修复。

### Q: 图片处理功能不生效？

**A:** 请确认：

1. 已在又拍云控制台创建缩略图版本
2. 插件配置中正确填写了缩略图版本名称
3. 图片格式在支持范围内（JPG、JPEG、PNG、BMP）

### Q: 如何从 v1.1 升级到 v1.2？

**A:** 直接覆盖插件文件即可，配置会自动保留。v1.2 移除了目录结构模式选择，升级后会自动使用自定义路径设置。

## 🔒 安全说明

- 本插件使用又拍云 API 进行文件操作
- 建议定期更换 Token 防盗链密钥
- 确保又拍云操作员账号权限设置合理

## 📥 下载

- **GitHub Releases**：[https://github.com/yourusername/UpyunFile/releases](https://github.com/yourusername/UpyunFile/releases)
- **直接下载**：[UpyunFile-v1.2.zip](#)

## 🤝 贡献

欢迎提交 Issue 或 Pull Request 来帮助改进这个插件！

## 🙏 致谢

- 原版插件：[https://github.com/codesee/UpyunFile](https://github.com/codesee/UpyunFile)
- 二改版本：[https://github.com/ShadowySpirits/UpyunFile](https://github.com/ShadowySpirits/UpyunFile)
- 三改版本：[https://github.com/liuran001/UpyunFile](https://github.com/liuran001/UpyunFile)
- Typecho 官方：[https://typecho.org](https://typecho.org)
- 又拍云官方：[https://www.upyun.com](https://www.upyun.com)

## 📄 许可证

本项目采用 MIT 许可证。详见 [LICENSE](LICENSE) 文件。

---

*最后更新：2026 年 04 月 03 日*
