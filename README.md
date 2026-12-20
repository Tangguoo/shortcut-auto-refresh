# Auto Refresh Shortcut for LiveContainer + SideStore

An iOS 27 Shortcut that refreshes your sideloaded apps automatically, so the 7-day free-account signature never expires. The automation trigger is built into the shortcut: **every 2 days at 5:00 AM** it runs **Refresh All Apps** (LiveContainer), waits 15 seconds, then shows a notification. No separate automation setup needed.

This setup assumes your loopback/VPN is already running all the time (for example Loon with a loopback plugin, always on, phone always on the local network). The shortcut itself does not connect or disconnect any VPN.

## Supported versions

- **iOS 27 or later** (iPhone / iPad): the built-in automation trigger inside the shortcut requires iOS 27. Tested on iOS 27.0.1.
- **iOS 26 and earlier:** the built-in trigger will not work. You can still import the shortcut and run it manually, but for scheduled refresh you must create a separate Personal Automation (Shortcuts → Automation → Time of Day → Run Immediately → choose this shortcut).
- **LiveContainer + SideStore combined build** with the Refresh All Apps action (tested with LiveContainer 3.8.13 / SideStore 0.7.0). Standalone SideStore users should use SideStore's own Refresh All Apps action instead.
- **Loopback:** any always-on loopback/VPN setup that already lets manual Refresh All succeed (for example Loon TestFlight 1027 or earlier with a loopback plugin; Loon 3.5.4+ removed IP Rewrite and cannot loop back).

## Requirements

- LiveContainer + SideStore (the combined build) installed, signed in, and able to refresh manually: open the built-in SideStore, go to **My Apps**, tap **Refresh All**, and confirm the counters go back to **7 DAYS**.
- Your loopback/VPN already on and working before you test the shortcut. Refreshing needs it; the shortcut will not turn it on for you.
- The phone on Wi-Fi / local network when the automation runs.

## Step 1: Download and import the shortcut

1. Download the file for your iOS version on your iPhone:
   - **iOS 27 or later:** [`auto-refresh.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh.shortcut) — automation trigger built in.
   - **iOS 26 and earlier:** [`auto-refresh-ios26.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh-ios26.shortcut) — no built-in trigger; set up a Personal Automation in Step 4B.
2. Open the downloaded file. The Shortcuts app will show an import preview.
3. Tap **Add Shortcut**.

The shortcut contains three actions:

1. **Refresh All Apps** (from LiveContainer)
2. **Wait** 15 seconds
3. **Show Notification** — "續簽完成，請確認 LiveContainer 剩餘天數已回到 7 天"

## Step 2: Fix the "Unknown Action" (one time, required)

LiveContainer is sideloaded and signed with your own Apple ID, so the **Refresh All Apps** action is tied to your signing Team ID. A shortcut file made on someone else's device carries their Team ID, so on your phone the first action may appear as **Unknown Action** ("Unable to run this action because the required app is missing"). This affects every shared LiveContainer/SideStore refresh shortcut, including the official ones. Fix it once:

1. Open the imported shortcut in the Shortcuts app (tap the **...** on its tile).
2. Tap the **×** on the **Unknown Action** to delete it.
3. In the search field at the bottom, type **LiveContainer**.
4. Tap **Refresh All Apps** to add it.
5. Long-press the new action and drag it to the very top, above **Wait**.
6. Optional: tap the **>** on **Refresh All Apps** and turn off **Show When Run** so it runs silently.

After this one-time fix, the shortcut is bound to your own LiveContainer and works from then on.

## Step 3: Test it manually

1. Make sure your loopback/VPN is on and the phone is on Wi-Fi.
2. In the shortcut editor, tap the **▶** play button at the bottom right. Or tap the shortcut tile once in the Shortcuts app.
3. Wait for the notification.
4. Open LiveContainer / built-in SideStore → **My Apps** and check that every app shows **Expires in 7 DAYS**.

If the counters did not reset, refresh manually once with **Refresh All** in SideStore to confirm the loopback and sign-in are fine, then test the shortcut again.

## Step 4A: iOS 27 or later — automation is already built in

On iOS 27 the automation trigger lives inside the shortcut itself. This shortcut already includes it:

- **Time:** 5:00 AM
- **Repeat:** every 2 days
- **Run automatically:** on
- **Notify when run:** off

So after importing and fixing the Unknown Action (Step 2), there is nothing else to set up. Tomorrow at 5:00 AM, and every 2 days after that, it refreshes on its own. To change the time or interval, open the shortcut and tap the 05:00 trigger block at the top.

Notes:

- Keep the phone charging, on Wi-Fi / local network, with your loopback/VPN on overnight.
- Every 2 days is plenty: the signature lasts 7 days, so even if one run fails you still have days of buffer.
- Check **My Apps** once in a while. If the counter ever drops below 3 days, refresh manually and check the loopback.

## Step 4B: iOS 26 and earlier — set up a Personal Automation

iOS 26 cannot store the trigger inside the shortcut, so create a Personal Automation once. Example: every day at 5:00 AM.

1. Open the **Shortcuts** app and go to the **Automation** tab.
2. Tap **+** in the top right, then **Create Personal Automation**.
3. Choose **Time of Day**.
4. Set the time to **5:00 AM**, **Repeat: Daily**.
5. Select **Run Immediately** (not "Ask Before Running").
6. Tap **Next**, choose the **auto-refresh** shortcut, then **Done**.
7. Keep **Notify When Run** on for the first few days to confirm it fires, then turn it off if you like.

Daily is safer than every 2 days on iOS 26 because the automation cannot be bundled and checked as easily; the 7-day signature gives you plenty of buffer either way. Keep the phone charging, on Wi-Fi / local network, with your loopback/VPN on overnight.

## Troubleshooting

- **Unknown Action after import** — do Step 2. This is expected once per device.
- **"You are not signed in" / two-factor error** — open the built-in SideStore once, sign in again under **Settings**, refresh manually, then test the shortcut.
- **Refresh fails only from the shortcut, manual refresh works** — make sure the loopback/VPN is actually on at the scheduled time, the phone is on Wi-Fi, and try running the shortcut manually while the phone is unlocked. If it still fails, move the automation to a time when you are using the phone.
- **Nothing happens at 5:00 AM** — open the shortcut and check the 05:00 trigger block at the top is enabled, and that the phone was powered on.
- **Counters keep counting down** — the automation is not succeeding. Refresh manually right away so the apps do not expire, then work through the points above.

## Files

- `auto-refresh.shortcut` — iOS 27+ signed shortcut with built-in automation trigger.
- `auto-refresh.plist` — XML source of the iOS 27+ version.
- `auto-refresh-ios26.shortcut` — iOS 26 and earlier signed shortcut, no built-in trigger.
- `auto-refresh-ios26.plist` — XML source of the iOS 26 version.

---

# LiveContainer + SideStore 自動續簽捷徑

一個 iOS 27 捷徑，自動刷新你側載的 app，讓免費帳號 7 天簽名永遠不過期。自動化觸發已內建在捷徑裡： **每 2 天早上 5:00** 執行 LiveContainer 的 **Refresh All Apps**、等待 15 秒，然後顯示通知。不用另外設定自動化。

這個設定假設你的回環／VPN 一直開著（例如 Loon 加回環插件 24 小時開啟、手機一直連著局域網）。捷徑本身不會連接或斷開任何 VPN。

## 支援版本

- **iOS 27 或更新**（iPhone / iPad）：捷徑內建的自動化觸發需要 iOS 27。已在 iOS 27.0.1 測試。
- **iOS 26 或更舊**：內建觸發不能用。捷徑仍可導入手動執行，但定時刷新要另外建立個人自動化（捷徑 → 自動化 → 一天中的時間 → 立即執行 → 選這個捷徑）。
- **LiveContainer + SideStore 合包**，需帶 Refresh All Apps 動作（已用 LiveContainer 3.8.13 / SideStore 0.7.0 測試）。單獨 SideStore 用戶請改用 SideStore 自己的 Refresh All Apps 動作。
- **回環**：任何已能讓手動 Refresh All 成功的常開回環／VPN（例如 Loon TestFlight 1027 或更早加回環插件；Loon 3.5.4+ 已刪除 IP Rewrite，不能回環）。

## 前提條件

- 已安裝 LiveContainer + SideStore 合包、已登入，並且手動刷新成功過：打開內建 SideStore，進 **My Apps**，點 **Refresh All**，確認天數回到 **7 DAYS**。
- 測試捷徑之前，回環／VPN 已經開著而且能用。刷新需要它，捷徑不會幫你打開。
- 自動化執行時，手機連著 Wi-Fi／局域網。

## 第一步：下載並導入捷徑

1. 在 iPhone 上下載對應你 iOS 版本的檔案：
   - **iOS 27 或更新**：[`auto-refresh.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh.shortcut) —— 自動化觸發已內建。
   - **iOS 26 或更舊**：[`auto-refresh-ios26.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh-ios26.shortcut) —— 沒有內建觸發，照第四步 B 設定個人自動化。
2. 打開下載的檔案，捷徑 App 會顯示導入預覽。
3. 點 **加入捷徑**。

捷徑包含三個動作：

1. **Refresh All Apps**（LiveContainer 提供）
2. **等待** 15 秒
3. **顯示通知** ——「續簽完成，請確認 LiveContainer 剩餘天數已回到 7 天」

## 第二步：修復「未知的動作」（只需一次，必須做）

LiveContainer 是側載的，用你自己的 Apple ID 簽名，所以 **Refresh All Apps** 這個動作綁的是你的簽名 Team ID。在別人裝置上做的捷徑檔帶的是別人的 Team ID，到了你的手機上，第一個動作就可能顯示為 **未知的動作**（「無法執行此動作，因為遺失所需的 App」）。所有分享出來的 LiveContainer／SideStore 刷新捷徑都有這個問題，官方的也一樣。改一次就好：

1. 在捷徑 App 打開導入的捷徑（點它右上角的 **...**）。
2. 點 **未知的動作** 右上角的 **×** 把它刪掉。
3. 在下方搜尋框輸入 **LiveContainer**。
4. 點 **Refresh All Apps** 把它加進來。
5. 長按新加的動作，把它拖到最上面，放在 **等待** 之前。
6. 可選：點 **Refresh All Apps** 右邊的 **>**，把 **執行時顯示** 關掉，讓它靜默執行。

改完這一次，捷徑就綁定你自己的 LiveContainer，之後一直能用。

## 第三步：手動測試一次

1. 確認回環／VPN 開著，手機連著 Wi-Fi。
2. 在捷徑編輯頁點右下角的 **▶** 播放按鈕，或在捷徑 App 裡點一次捷徑圖塊。
3. 等通知出現。
4. 打開 LiveContainer／內建 SideStore → **My Apps**，確認每個 app 都顯示 **Expires in 7 DAYS**。

如果天數沒有重置，先在 SideStore 裡手動點一次 **Refresh All**，確認回環和登入狀態沒問題，再重新測試捷徑。

## 第四步 A：iOS 27 或更新——自動化已內建

iOS 27 的自動化觸發直接寫在捷徑裡面，這個捷徑已經包含：

- **時間**：早上 5:00
- **重複**：每 2 天
- **自動化操作**：開
- **通知**：關

所以導入並修好未知動作（第二步）之後，不用再做任何設定。明天早上 5 點、之後每 2 天，它會自己刷新。想改時間或間隔，打開捷徑點最上面的 05:00 觸發區塊即可。

注意事項：

- 手機整夜保持充電、連著 Wi-Fi／局域網、回環／VPN 開著。
- 每 2 天一次綽綽有餘：簽名有 7 天，就算某次失敗也還有好幾天緩衝。
- 偶爾看一眼 **My Apps**。如果天數掉到 3 天以下，立刻手動刷新並檢查回環。

## 第四步 B：iOS 26 或更舊——設定個人自動化

iOS 26 不能把觸發存在捷徑裡，所以要自己建一次個人自動化。範例：每天早上 5:00。

1. 打開 **捷徑** App，切到 **自動化** 分頁。
2. 點右上角 **+**，再點 **建立個人自動化**。
3. 選擇 **一天中的時間**。
4. 時間設 **早上 5:00**， **重複：每天**。
5. 選 **立即執行**（不要選「執行前詢問」）。
6. 點 **下一步**，選擇 **auto-refresh** 捷徑，再點 **完成**。
7. 頭幾天保留 **執行時通知**，確認有觸發，之後可以關掉。

iOS 26 建議每天跑，比每 2 天更穩；簽名有 7 天，緩衝很夠。手機整夜保持充電、連著 Wi-Fi／局域網、回環／VPN 開著。

## 疑難排解

- **導入後顯示未知的動作** —— 做第二步。每台裝置預期只會遇到一次。
- **「尚未登入」／兩步驟驗證錯誤** —— 打開內建 SideStore 一次，在 **Settings** 重新登入，手動刷新成功後再測試捷徑。
- **只有捷徑刷新失敗、手動刷新正常** —— 確認排程時間回環／VPN 真的開著、手機連著 Wi-Fi，並在手機解鎖時手動跑一次捷徑測試。還是不行，就把自動化改到你正在用手機的時間。
- **早上 5 點什麼都沒發生** —— 打開捷徑檢查最上面的 05:00 觸發區塊是否啟用，以及當時手機是否開機。
- **天數一直往下掉** —— 自動化沒有成功。先立刻手動刷新，別讓 app 過期，再逐項檢查上面的問題。

## 檔案說明

- `auto-refresh.shortcut` —— iOS 27+ 已簽名捷徑，自動化觸發已內建。
- `auto-refresh.plist` —— iOS 27+ 版 XML 原始碼。
- `auto-refresh-ios26.shortcut` —— iOS 26 或更舊已簽名捷徑，沒有內建觸發。
- `auto-refresh-ios26.plist` —— iOS 26 版 XML 原始碼。
