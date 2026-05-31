# 豆瓣图书标签网页下载器 (Douban Book Tag Downloader)

这是一个基于 Python + Selenium 的轻量级豆瓣图书标签页面批量下载工具。它可以自动开启浏览器，批量打开指定的豆瓣图书标签页面，并将完整的网页源码（HTML）保存至本地。

适合用于豆瓣图书数据的离线分析、爬虫前置数据备份以及学术研究等场景。

## 🚀 功能特点

- **多标签页并发打开**：利用浏览器标签页（Tabs）并行加载，提高页面获取效率。
- **自动解析命名**：自动从 URL 中解析并还原中文标签名称，自动将本地网页命名为 `tab-{标签名}.html`。
- **简易配置**：内置 150+ 豆瓣图书主流标签，支持按范围或切片自由下载。
- **避开基础反爬**：使用真实的浏览器环境（Selenium）渲染页面，降低被豆瓣直接拦截的概率。

## 🛠️ 安装与配置

### 1. 克隆/下载项目

首先将本仓库克隆或下载到本地：

```bash
git clone https://github.com/您的用户名/douban_download.git
cd douban_download
```

### 2. 安装依赖

确保本地已安装 Python 3.7+。然后在项目根目录下运行：

```bash
pip install -r requirements.txt
```

### 3. 安装 WebDriver 浏览器驱动

本工具默认使用 **Chrome** 浏览器：
1. 确保您的电脑上已安装 Google Chrome。
2. Selenium 4+ 在多数情况下会自动下载并配置匹配的 `chromedriver`。
3. 如果遇到浏览器驱动报错，请手动下载与您 Chrome 版本相对应的 [ChromeDriver](https://googlechromelabs.github.io/chrome-for-testing/)，并将其路径加入到系统环境变量中。

---

## 📖 使用说明

### 1. 运行下载

直接运行 `dd.py` 脚本：

```bash
python dd.py
```

运行后，程序将执行以下操作：
1. 启动 Chrome 浏览器。
2. 在新标签页中批量打开指定范围的豆瓣标签 URL。
3. 循环切换每一个标签页，获取当前的页面源码，并以 `tab-{标签名}.html` 保存到当前目录下。

### 2. 自定义修改

在 `dd.py` 中，你可以轻松调整下载配置：

- **修改下载范围**：
  在第 158 行代码中，你可以通过修改 `range` 来控制下载 `urls` 列表中的哪一部分标签。例如，下载前 20 个标签：
  ```python
  for i in range(0, 20):
      driver.execute_script(f"window.open('{urls[i]}', '_blank');")
  ```

- **自定义标签列表**：
  直接在 `urls` 列表中添加或修改你感兴趣的豆瓣图书标签。

---

## ⚠️ 注意事项

1. **反爬与封禁**：豆瓣具有严格的反爬虫机制。一次性打开过多的标签页可能触发豆瓣的验证码或 IP 临时封禁。建议分批次下载，并在循环中根据需要引入适当的延时（例如 `time.sleep`）。
2. **内存占用**：一次性打开几十个 Chrome 标签页会占用大量内存，请根据您的电脑配置调整 `range` 范围。

## 📄 开源协议

本项目采用 [MIT License](LICENSE) 开源协议。
