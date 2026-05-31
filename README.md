# Douban Book Tag Downloader

A lightweight Python + Selenium tool for batch downloading Douban book tag pages. It automatically opens the browser, loads multiple target pages in new tabs, and saves the fully rendered HTML source code locally.

Ideal for offline Douban book data analysis, crawler pre-scraping, and academic research.

*Read this in other languages: [简体中文](README_zh.md)*

## 🚀 Features

- **Multi-Tab Concurrent Loading**: Opens target URLs in browser tabs concurrently to speed up the loading process.
- **Auto-Naming**: Automatically extracts and decodes Chinese tag names from URLs, saving pages with descriptive filenames like `tab-{tag_name}.html`.
- **Preconfigured Tags**: Built-in list of over 150 popular Douban book tags. Supports custom ranges or slices.
- **Anti-Bot Bypass**: Uses Selenium with a real browser environment to render pages, reducing the likelihood of getting immediately blocked by Douban.

## 🛠️ Installation & Setup

### 1. Clone/Download the Repository

```bash
git clone https://github.com/your-username/douban_download.git
cd douban_download
```

### 2. Install Dependencies

Make sure you have Python 3.7+ installed. Run:

```bash
pip install -r requirements.txt
```

### 3. Setup WebDriver

By default, the script uses **Google Chrome**:
1. Ensure Google Chrome is installed on your machine.
2. In Selenium 4+, the webdriver (`chromedriver`) is usually downloaded and managed automatically.
3. If you encounter driver issues, manually download the matching version of [ChromeDriver](https://googlechromelabs.github.io/chrome-for-testing/) and add it to your system's PATH.

---

## 📖 Usage

### 1. Run the script

Simply execute the `dd.py` script:

```bash
python dd.py
```

What the script does:
1. Launches Chrome.
2. Opens the specified range of book tags in new browser tabs.
3. Switches through each open tab, reads the page HTML source, and saves it as `tab-{tag_name}.html` in the project directory.

### 2. Customizing Download Configuration

You can easily adjust the settings in [dd.py](dd.py):

- **Change download range**:
  Modify the `range` in line 158 to decide which slice of the `urls` list to download. For example, to download the first 20 tags:
  ```python
  for i in range(0, 20):
      driver.execute_script(f"window.open('{urls[i]}', '_blank');")
  ```

- **Customize tag list**:
  Add or modify URLs in the `urls` list to download tags of your choice.

---

## ⚠️ Notes

1. **Anti-Scraping / IP Blocks**: Douban has strict rate limits. Opening too many tabs at once may trigger Captchas or temporary IP bans. It is recommended to download in small batches and add delays (e.g., `time.sleep`) if needed.
2. **Memory Usage**: Opening dozens of tabs in Chrome can consume significant RAM. Adjust the slice range based on your hardware capabilities.

## 📄 License

This project is licensed under the [MIT License](LICENSE).
