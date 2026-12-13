> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# 📈 TradingViewFree

**TradingViewFree** is a Python-based trading support tool that runs directly alongside **TradingView Desktop**. It provides a complete set of technical analysis drawing tools and smooth ad-popup blocking right on your workspace.

> **A small note:** I originally got this from somewhere online (unfortunately, I can’t remember the exact author/source anymore), then brought it back and *vibecoded* it into this version. I’m sharing it here simply for anyone who happens to come across this repo and finds it useful!

## ✨ Key Features

* **🖥️ Direct integration with TradingView Desktop:** Seamless connection, optimized for use directly in the desktop app.

* **🎨 Diverse drawing toolkit:** Includes full technical tool groups such as lines (`lines`), Fibonacci (`fib`), geometry (`geometry`), and trading measurement tools (`trading`).

* **🛡️ Ad popup blocking:** Removes upgrade prompts and distracting ads from the TradingView Desktop interface.

* **🌐 Multilingual support:** Comes with built-in **Vietnamese** (`vi.js`) and **English** (`en.js`) interfaces.

* **💾 Automatic local data storage:** All drawings are synchronized and saved safely right on your local computer.

## 📁 Project Structure

```
TradingView_Ultimate/
├── assets/
│   ├── core/              # Xử lý logic cốt lõi (anchor, events, state)
│   ├── draw/              # Engine kết xuất hình vẽ và nhận diện tương tác (render, hit)
│   ├── i18n/              # Gói ngôn ngữ (en.js, vi.js)
│   ├── ui/                # Giao diện thanh công cụ, modal, style và các hình vẽ (shapes)
│   └── app.ico            # Biểu tượng ứng dụng
├── main.py                # File khởi chạy chính của chương trình
├── requirements.txt       # Danh sách thư viện Python cần thiết
├── TradingViewFree.spec   # Cấu hình đóng gói file thực thi (.exe) bằng PyInstaller
└── README.md              # Tài liệu hướng dẫn sử dụng
```

## 🚀 Installation & Usage

### Option 1: Use the `.exe` build right away (Recommended)

1. Go to the [**Releases**](https://github.com/Od-TripleD/TradingView_Free/releases) section on the repository page.

2. Download the latest `.exe` file to your computer.

3. Open **TradingView Desktop** and run the downloaded `.exe` directly to use it.

### Option 2: Run from Python source

1. **Install dependencies:**
   Open Terminal / CMD in the project directory and run:

   ```bash
   pip install -r requirements.txt
   ```

2. **Launch the tool:**

   * **Normal run (with a console window for logs):**

     ```bash
     python main.py
     ```

   * **Background run (no black CMD window):**

     ```bash
     pythonw main.py
     ```

## 💾 Data Storage

All your drawing data is automatically saved locally at:

```
%LOCALAPPDATA%\TradingViewFree\drawings.json
```

> **Tip:** You can back up the `drawings.json` file regularly or move it to another computer to keep all your technical analysis lines intact.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
