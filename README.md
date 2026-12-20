# 自動續簽捷徑（LiveContainer + SideStore / Loon 回環）

每七天側載續簽用的 iOS 捷徑。回環只走 Loon，不切其他 App。

## 前提

- Loon 停在 TestFlight 1027 或更早（IP Rewrite 還在的版本），回環插件已啟用：
  `https://raw.githubusercontent.com/Tangguoo/loon-plugins/main/loopback.plugin`
- LiveContainer + SideStore 合包已裝好、已登入，手動 Refresh All 成功過一次。
- 續簽時手機要連著 Wi-Fi。

## 捷徑內容

1. 取得網路詳細資訊（Wi-Fi 名稱）
2. 如果有任何值（沒連 Wi-Fi 就不跑）
3. 設定 VPN → 連接（首次導入後在捷徑裡把 VPN 選成 Loon）
4. 等待 5 秒
5. Refresh All Apps（LiveContainer 提供的動作；若顯示未知動作，刪掉它，從 LiveContainer 動作列表重新添加）
6. 等待 30 秒
7. 顯示通知「續簽完成」
8. 結束如果

## 檔案

- `auto-refresh.shortcut`：捷徑檔（已簽名，可直接導入；下載連結：https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh.shortcut ）
- `auto-refresh.plist`：同一捷徑的 XML 原始碼，方便查看和修改

## 自動化

捷徑 App → 自動化 → 個人自動化 → 一天中的時間 → 每天晚上連著家裡 Wi-Fi 的時間（例如 21:00）→ 立即執行 → 選「自動續簽」。

每天跑一次比每週跑一次穩，證書有 7 天緩衝，漏一天也不慌。先手動跑一次，確認 LiveContainer 剩餘天數回到 7 天，再開自動化。
