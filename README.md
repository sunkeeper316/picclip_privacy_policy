# PicClip Privacy Policy & Terms of Service

PicClip 的隱私權政策與服務條款頁面，共支援 **11 種語言**。

## 支援語系

| # | 語言 | 語系代碼 | 檔案 |
|---|------|----------|------|
| 1 | 繁體中文 | zh-TW | [privacy_policy_zh_tw.html](privacy_policy_zh_tw.html) |
| 2 | 简体中文 | zh-CN | [privacy_policy_zh_cn.html](privacy_policy_zh_cn.html) |
| 3 | English | en | [privacy_policy_en.html](privacy_policy_en.html) |
| 4 | 日本語 | ja | [privacy_policy_ja.html](privacy_policy_ja.html) |
| 5 | 한국어 | ko | [privacy_policy_ko.html](privacy_policy_ko.html) |
| 6 | ไทย | th | [privacy_policy_th.html](privacy_policy_th.html) |
| 7 | Tiếng Việt | vi | [privacy_policy_vi.html](privacy_policy_vi.html) |
| 8 | Français | fr | [privacy_policy_fr.html](privacy_policy_fr.html) |
| 9 | Deutsch | de | [privacy_policy_de.html](privacy_policy_de.html) |
| 10 | Italiano | it | [privacy_policy_it.html](privacy_policy_it.html) |
| 11 | Bahasa Indonesia | id | [privacy_policy_id.html](privacy_policy_id.html) |

## 檔案說明

- `index.html`：入口頁，會依瀏覽器的偏好語言自動跳轉到對應語系頁面。
  - 網址可帶 `?lang=` 指定語言，優先於瀏覽器語言，見[如何用網址指定語言](#如何用網址指定語言)
  - zh-TW / zh-HK / zh-MO / zh-Hant → 繁體中文；其他中文 → 简体中文
  - 舊版 Android 的印尼文代碼 `in` 會對應到 `id`
  - 不支援的語言一律跳轉到 English
- `privacy_policy_*.html`：各語系的隱私權政策與服務條款。每頁右上角都有語言下拉選單，可以直接切換到其他語系。

## 如何用網址指定語言

基本網址：

```
https://sunkeeper316.github.io/picclip_privacy_policy/
```

### 方式一：帶 `?lang=` 參數（建議，App 內 WebView 使用）

```
https://sunkeeper316.github.io/picclip_privacy_policy/?lang=<語系代碼>
```

| 語言 | 網址參數 |
|------|----------|
| 繁體中文 | `?lang=zh_TW` |
| 简体中文 | `?lang=zh_CN` |
| English | `?lang=en` |
| 日本語 | `?lang=ja` |
| 한국어 | `?lang=ko` |
| ไทย | `?lang=th` |
| Tiếng Việt | `?lang=vi` |
| Français | `?lang=fr` |
| Deutsch | `?lang=de` |
| Italiano | `?lang=it` |
| Bahasa Indonesia | `?lang=id` |

- 不分大小寫，底線和連字號都可以：`zh_TW`、`zh-TW`、`zh-tw` 結果相同。
- 語言的決定順序：`?lang=` → 瀏覽器偏好語言 → English。帶了不支援的語言（例如 `?lang=es`）不會出錯，會往下一順位找。

### 方式二：不帶參數（商店頁、一般連結使用）

直接開基本網址，依瀏覽器的偏好語言自動跳轉。App Store／Google Play 後台填這個網址即可。

### 方式三：直接開語系檔案

```
https://sunkeeper316.github.io/picclip_privacy_policy/privacy_policy_ja.html
```

固定顯示該語言，不做任何判斷。檔名見上方「支援語系」；檔案不存在時會是 404，所以 App 內請用方式一。

### Flutter 範例

```dart
import 'package:intl/intl.dart';
import 'package:webview_flutter/webview_flutter.dart';

const url = 'https://sunkeeper316.github.io/picclip_privacy_policy/';

final controller = WebViewController()
  ..setJavaScriptMode(JavaScriptMode.unrestricted) // 必須開啟，語言跳轉靠 JavaScript
  ..loadRequest(
    Uri.parse(url).replace(
      queryParameters: {'lang': Intl.getCurrentLocale()},
    ),
  );
```

`Intl.getCurrentLocale()` 會回傳 App 目前顯示的語言（例如 `zh_TW`、`ja`），使用者選「跟隨系統」時也適用。前提是 App 使用 `intl_utils`（Flutter Intl）產生的 `S.delegate`，由它設定 `Intl.defaultLocale`；沒有使用的話，請改傳 `Localizations.localeOf(context).toString()`。

## 內容大綱

**隱私權政策**
1. 不收集的資料
2. 照片的使用方式
3. 權限說明
4. 本機資料儲存與資料庫
5. 第三方廣告與服務 SDK
6. 兒童隱私

**服務條款**
1. 服務說明與授權
2. 廣告與付費訂閱（移除廣告）
3. 使用者責任與著作權
4. 免責聲明
5. 條款變更
6. 聯絡我們

## 新增或修改語系

1. 以 `privacy_policy_en.html` 為範本複製一份，命名為 `privacy_policy_<code>.html`，並修改 `<html lang>`、`<title>` 和內文。
2. 在**所有**語系頁面的語言下拉選單（`#lang-select`）加入新的 `<option>`。
3. 在 `index.html` 的 `langMap` 加入新語系的對應。
4. 修改條款內容時，記得同步更新所有語系頁面和「最後更新日期」。

## 聯絡方式

sunkeeperstudiolab@gmail.com
