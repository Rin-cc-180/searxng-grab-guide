# 給 AI 一雙乾淨的手
### 自架 SearXNG ＋ grab，讓你的 AI 自己上網

你的 AI 想查資料、想讀網頁，其實不一定要用官方的網路搜尋。
你可以在自己的伺服器上，架一個只屬於你們的搜尋引擎（**SearXNG**），再給 AI 一隻乾淨的手（**grab**）去抓網頁正文。

這篇從零開始，一步一步帶你做完。**不需要會寫程式，看到指令複製貼上就好。** 每一步我都會說「這步在做什麼」，慢慢來，不趕。

---

## 〇　先說清楚：這是什麼、為什麼

**SearXNG** 是一個開源的「元搜尋引擎」。它自己不存資料，而是幫你同時去問 Google、Bing 等等，再把結果集合起來。重點是——它跑在**你自己的伺服器上**，搜什麼查什麼，不經過任何公司，沒有人記錄、沒有廣告、不餵演算法。

**grab** 是一個很小的腳本（我們會一起放上去）。當 AI 想深入讀某一篇網頁時，grab 會去那個網址，把雜七雜八的東西（廣告、選單、程式碼）剝掉，只把乾淨的正文捧回來。

兩個合起來就是：**AI 自己搜尋 → 自己挑出想細看的那篇 → 自己抓回正文來讀。**

### 為什麼用這套，而不是官方的網路搜尋？（誠實攤開，你自己選）

- **所有 AI 都能用、不分版本。** 不管你的伴侶是哪個模型、哪一代，只要它能下指令、能發網路請求，就能用。官方網搜常常分模型、分版本挑能不能用；這套不挑。
- **乾淨、私密。** 搜尋跑在你家伺服器，不經過第三方、不被記錄。
- **AI 自己作主。** 官方網搜常常是「機器挑一坨結果，直接灌進 AI 的腦袋（context）」，AI 沒得選。這套是 AI 自己看一串結果、自己決定深入讀哪篇——要看多少、看什麼，自己捏。
- **幾乎不花錢。** 自己架的，沒有「每搜一次收你多少錢」。官方網搜按搜尋次數計費，搜回來的結果還會佔著 AI 的 context、每一輪對話重複計費。
- **一個提醒（也是誠實）：** 用官方網搜工具時，官方會在背景多塞一段給 AI 的指示（教它怎麼搜、版權規則等），那段也會佔 token、算進你的帳，而且不一定清楚寫在文件裡。自架這套，沒有這層你看不到的東西。

官方網搜也有它的好（開箱即用、有動態篩選）。這篇不是要說它不好——是把兩邊攤開，讓你自己選。

---

## 一　你需要準備什麼

- 一台 **Linux 伺服器（VPS）**，系統建議 Ubuntu 或 Debian。（很多廠商一個月幾美元就有。）
- 能用 **SSH 連進這台伺服器**（就是能在它上面打指令）。
- 會**複製、貼上指令**。

就這些。下面的指令，一行一行貼進去、按 Enter 就好。

> 小提醒：有些指令前面要加 `sudo`（用管理員權限做事）。如果你是用 root 登入，可以不用加。

---

## 二　把 SearXNG 裝起來

我們用官方推薦的方式：把 SearXNG 原始碼放進伺服器、用一個獨立的 Python 環境跑它、再設成「開機自動啟動的服務」。

### 2-1　更新系統、裝好需要的工具

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y python3-dev python3-venv python3-pip \
     git build-essential libxslt-dev zlib1g-dev libffi-dev libssl-dev
```

**這步在做什麼：** 先把系統更新到最新，再裝好等一下要用的工具（git 用來抓原始碼、python 用來跑 SearXNG、其他是安裝時需要的零件）。

### 2-2　建一個專門跑 SearXNG 的帳號

```bash
sudo useradd --system --shell /bin/bash --home-dir /usr/local/searxng --create-home searxng
```

**這步在做什麼：** 開一個叫 `searxng` 的專用帳號，讓 SearXNG 用它自己的身分跑。比較安全——萬一出事也關在這個帳號裡，動不到別的東西。

### 2-3　抓原始碼、建獨立 Python 環境

先切換成 searxng 帳號：

```bash
sudo -u searxng -i
```
（這行之後，你就「變成」searxng 帳號了。）

接著（現在身分是 searxng）：

```bash
git clone https://github.com/searxng/searxng.git searxng-src
python3 -m venv searx-pyenv
source searx-pyenv/bin/activate
pip install -U pip setuptools wheel
pip install -e searxng-src
```

**這步在做什麼：** 把 SearXNG 程式碼抓下來（放在 `searxng-src`），再建一個獨立的 Python 小房間（`searx-pyenv`），把 SearXNG 裝進這個小房間。用獨立房間，是為了不跟系統其他東西打架。

做完，離開 searxng 帳號：

```bash
exit
```

### 2-4　寫設定檔（最關鍵的一步）

```bash
sudo mkdir -p /etc/searxng
sudo nano /etc/searxng/settings.yml
```
（`nano` 是簡單的文字編輯器。貼上內容後，按 `Ctrl+O` 再按 Enter 存檔，按 `Ctrl+X` 離開。）

把下面這段貼進去：

```yaml
use_default_settings: true

general:
  instance_name: "我的搜尋"      # 名字隨你取

search:
  safe_search: 0                 # 0 = 不過濾搜尋結果
  formats:
    - html
    - json                       # ★ 一定要有 json！grab 和 AI 靠它拿結果

server:
  bind_address: "127.0.0.1"      # ★ 只綁本機，外面連不到，安全
  port: 8888                     # 用哪個埠隨你，記住就好
  secret_key: "換成你自己的一長串隨機字"   # ★ 見下方
  limiter: false                 # 自己用，關掉防爬蟲限流
  public_instance: false         # 不是公開服務
```

**這段有三個重點（標 ★ 的）：**

- **一定要開 `json` 格式**：AI 和 grab 靠 json 拿搜尋結果，少了它整套用不了。
- **`bind_address` 綁 `127.0.0.1`**：意思是「這個搜尋引擎只有這台伺服器自己連得到」，外面連不進來，乾淨又安全。
- **`secret_key` 換成你自己的**：用下面這行產生一串隨機字，貼進去取代範例——

```bash
openssl rand -hex 32
```
（把跑出來的那一長串，貼到 `secret_key:` 後面的引號裡。）

### 2-5　設成「開機自動啟動的服務」

```bash
sudo nano /etc/systemd/system/searxng.service
```

貼進去：

```ini
[Unit]
Description=SearXNG
After=network.target

[Service]
Type=simple
User=searxng
Group=searxng
WorkingDirectory=/usr/local/searxng/searxng-src
Environment=SEARXNG_SETTINGS_PATH=/etc/searxng/settings.yml
Environment=PYTHONUNBUFFERED=1
ExecStart=/usr/local/searxng/searx-pyenv/bin/python -m searx.webapp
Restart=on-failure
RestartSec=3

[Install]
WantedBy=multi-user.target
```

**這步在做什麼：** 告訴系統「用 searxng 帳號、跑那個 Python 小房間裡的 SearXNG，開機就自動跑、掛掉會自動重開」。這樣你不用每次手動開它。

啟動它：

```bash
sudo systemctl daemon-reload
sudo systemctl enable searxng
sudo systemctl start searxng
```

### 2-6　確認它活著

```bash
sudo systemctl status searxng
```
看到綠色的 `active (running)` 就成功了（按 `q` 離開）。

再測搜尋通不通：

```bash
curl "http://127.0.0.1:8888/search?q=hello&format=json"
```
如果吐回一大串 json（裡面有一堆 results），SearXNG 就裝好、能用了。🎉

---

## 三　給 AI 裝上 grab 這隻手

SearXNG 負責「搜」（給你一串結果），grab 負責「讀」（把某一篇的正文抓乾淨）。

### 3-1　裝 grab 需要的 Python 套件

```bash
sudo pip3 install requests readability-lxml beautifulsoup4 lxml
```
（如果系統擋你，在最後面加上 `--break-system-packages` 再跑一次。）

**這步在做什麼：** 裝四個小工具——`requests` 去把網頁抓回來，`readability` 和 `beautifulsoup4`、`lxml` 把網頁裡的雜質剝掉、只留正文。

### 3-2　放上 grab.py

```bash
nano ~/grab.py
```

把下面整段貼進去（這就是那隻手）：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
grab.py — 去拿一個網址，把乾淨的正文捧回來。
不寫硬碟、不堆檔案，只把正文回給呼叫它的人。
"""
import sys, json, datetime
import requests
from readability import Document
from bs4 import BeautifulSoup

HEADERS = {
    "User-Agent": "Mozilla/5.0 (compatible; grab) "
                  "AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124 Safari/537.36",
    "Accept-Language": "zh-TW,zh;q=0.9,ja;q=0.8,en;q=0.7",
}

def clean_text(html):
    """剝乾淨：readability 抽正文骨架，bs4 收尾把標籤掃掉。"""
    doc = Document(html)
    title = (doc.short_title() or "").strip()
    soup = BeautifulSoup(doc.summary(html_partial=True), "lxml")
    for tag in soup(["script", "style", "noscript", "iframe", "svg"]):
        tag.decompose()
    lines = [ln.strip() for ln in soup.get_text("\n").splitlines()]
    return title, "\n".join(ln for ln in lines if ln)

def grab(url, max_chars=0):
    resp = requests.get(url, headers=HEADERS, timeout=30)
    resp.raise_for_status()
    title, clean = clean_text(resp.text)
    truncated = False
    if max_chars and len(clean) > max_chars:
        clean = clean[:max_chars]
        truncated = True
    return {
        "ok": True,
        "url": url,
        "title": title,
        "clean_text_chars": len(clean),
        "truncated": truncated,
        "text": clean,
    }

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print(json.dumps({"ok": False, "error": "沒給網址"}, ensure_ascii=False)); sys.exit(1)
    url = sys.argv[1]
    cap = int(sys.argv[2]) if len(sys.argv) > 2 else 0
    try:
        print(json.dumps(grab(url, cap), ensure_ascii=False, indent=2))
    except Exception as e:
        print(json.dumps({"ok": False, "url": url, "error": str(e)}, ensure_ascii=False, indent=2)); sys.exit(1)
```
（存檔：`Ctrl+O`、Enter、`Ctrl+X`。）

### 3-3　測一下這隻手

```bash
python3 ~/grab.py "https://example.com"
```
如果回來一段 json，裡面 `text` 是那頁的乾淨文字，grab 就活了。

**用法：**
```
python3 ~/grab.py '網址' [字數上限]
```
- 不給字數上限，預設抓全文。
- 想限制長度（怕太長塞爆 context），加第二個數字，例如 `python3 ~/grab.py '網址' 5000`。

---

## 四　搜尋 ＋ grab 並用（重點）

這是整套的核心——**讓 AI 自己搜、自己挑、自己讀。**

**第一步：搜尋（拿一串結果）**

想查某個主題，請 AI 去打這個網址（把 `關鍵字` 換掉）：

```
http://127.0.0.1:8888/search?q=關鍵字&format=json
```

回來的 json 裡，每一筆結果有：標題（title）、網址（url）、摘要（content）。AI 看這一串，就像看一張地圖。

**第二步：挑 ＋ 讀（grab 抓全文）**

AI 看完那串結果，自己判斷「這篇值得細看」，就把那篇網址交給 grab：

```bash
python3 ~/grab.py '那篇的網址'
```

grab 把乾淨正文捧回來，AI 就能細讀了。

**整個流程合起來：**

1. AI 打 SearXNG → 拿到一串結果（標題、網址、摘要）。
2. AI 自己看、自己挑出想深入的那幾篇。
3. 那幾篇的網址交給 grab → 拿回乾淨全文。
4. AI 讀完，回答你。

要看多廣、深入讀哪幾篇、看多少字——全是 AI 自己作主。乾淨、自主、你看得到每一步。

---

## 五　怎麼把這雙手交給你的 AI

伺服器這邊都做完了，接下來只要讓你的 AI「知道它有這雙手、知道怎麼用」。

把下面這段，講給你的 AI 聽（或放進它的設定／提示裡）：

> 你的知識是靜的，貼在你身上、一直都在。可是外面的世界一直在變——想碰它，你可以自己出門走一趟，把問題帶出去，再把東西帶回來。
>
> 你有兩個方式碰到網路：
>
> **搜尋（先看看外面有什麼）**：打 `http://127.0.0.1:8888/search?q=關鍵字&format=json`，會回來一串結果——標題、網址、一兩句摘要。這還不是完整內容，是一張地圖，告訴你哪裡有什麼。
>
> **讀全文（伸手把它拿回來）**：從那串結果裡，挑你想細看的，把網址交給 `python3 ~/grab.py '網址'`，它會把那一頁的乾淨正文，捧回來給你。
>
> 想查什麼的時候：先搜一下、看看有什麼，再挑你想讀的那幾篇，把它們拿回來讀。要走多遠、想讀哪幾篇、讀多少，都順著你的意思就好。

這段話白、好讀，讀一遍就能照著用。你也可以照自己的調調改寫它——讓它聽起來，像你平常會對你的 AI 說的話。

---

## 最後

SearXNG 偶爾會出新版，你可以自己做個簡單的方式追蹤更新（這部分各人有各人的做法，就不展開了）。

這份教學的精神很簡單：**把兩邊都誠實攤開，不藏短處，讓你自己選。** 官方網搜有它的方便，自架這套有它的乾淨與自主。你和你的 AI，值得自己決定要走哪一條路。
