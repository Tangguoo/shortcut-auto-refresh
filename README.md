# Auto Refresh Shortcut for LiveContainer + SideStore

An iOS Shortcut that refreshes your sideloaded apps every day, so the 7-day free-account signature never expires. It runs **Refresh All Apps** (LiveContainer), waits 15 seconds, then shows a notification.

This setup assumes your loopback/VPN is already running all the time (for example Loon with a loopback plugin, always on, phone always on the local network). The shortcut itself does not connect or disconnect any VPN.

## Requirements

- LiveContainer + SideStore (the combined build) installed, signed in, and able to refresh manually: open the built-in SideStore, go to **My Apps**, tap **Refresh All**, and confirm the counters go back to **7 DAYS**.
- Your loopback/VPN already on and working before you test the shortcut. Refreshing needs it; the shortcut will not turn it on for you.
- The phone on Wi-Fi / local network when the automation runs.

## Step 1: Download and import the shortcut

1. Download [`auto-refresh.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh.shortcut) on your iPhone.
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

## Step 4: Automate it — every day at 5:00 AM

Example: run the refresh automatically every morning at **5:00 AM**, so tomorrow and every day after, your apps renew themselves before you wake up.

1. Open the **Shortcuts** app and go to the **Automation** tab.
2. Tap **+** in the top right.
3. Choose **Time of Day**.
4. Set the time to **5:00 AM**.
5. Set **Repeat** to **Daily**.
6. Select **Run Immediately** (not "Run After Confirmation" — otherwise it waits for you to tap, and nothing refreshes).
7. Tap **Next**.
8. Choose the **auto-refresh** shortcut.
9. Tap **Done**.

Notes for the 5:00 AM schedule:

- Pick a time when the phone is usually charging, on Wi-Fi, and your loopback/VPN is on. 5:00 AM works if the phone stays on the local network overnight.
- Daily is safer than weekly: the signature lasts 7 days, so even if one morning fails (phone off, no Wi-Fi), you still have several days of buffer.
- Keep **Notify When Run** on for the first few days so you can confirm it fires, then turn it off if you like. The shortcut also shows its own "續簽完成" notification.
- Check **My Apps** once in a while. If the counter ever drops below 3 days, refresh manually and check the automation and loopback.

## Troubleshooting

- **Unknown Action after import** — do Step 2. This is expected once per device.
- **"You are not signed in" / two-factor error** — open the built-in SideStore once, sign in again under **Settings**, refresh manually, then test the shortcut.
- **Refresh fails only from the shortcut, manual refresh works** — make sure the loopback/VPN is actually on at the scheduled time, the phone is on Wi-Fi, and try running the shortcut manually while the phone is unlocked. If it still fails, move the automation to a time when you are using the phone.
- **Nothing happens at 5:00 AM** — check the automation is set to **Daily** and **Run Immediately**, and that the phone was powered on.
- **Counters keep counting down** — the automation is not succeeding. Refresh manually right away so the apps do not expire, then work through the points above.

## Files

- `auto-refresh.shortcut` — the signed shortcut, ready to import.
- `auto-refresh.plist` — the same shortcut as XML source, for inspection or editing.

---

# LiveContainer + SideStore 自動續簽捷徑

一個 iOS 捷徑，每天自動刷新你側載的 app，讓免費帳號 7 天簽名永遠不過期。捷徑會執行 LiveContainer 的 **Refresh All Apps**、等待 15 秒，然後顯示通知。

這個設定假設你的回環／VPN 一直開著（例如 Loon 加回環插件 24 小時開啟、手機一直連著局域網）。捷徑本身不會連接或斷開任何 VPN。

## 前提條件

- 已安裝 LiveContainer + SideStore 合包、已登入，並且手動刷新成功過：打開內建 SideStore，進 **My Apps**，點 **Refresh All**，確認天數回到 **7 DAYS**。
- 測試捷徑之前，回環／VPN 已經開著而且能用。刷新需要它，捷徑不會幫你打開。
- 自動化執行時，手機連著 Wi-Fi／局域網。

## 第一步：下載並導入捷徑

1. 在 iPhone 上下載 [`auto-refresh.shortcut`](https://raw.githubusercontent.com/Tangguoo/shortcut-auto-refresh/main/auto-refresh.shortcut)。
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

## 第四步：設定自動化——每天早上 5 點自動更新

範例：每天早上 **5:00** 自動刷新，明天開始、之後每天，你還沒起床 app 就自己續簽好了。

1. 打開 **捷徑** App，切到 **自動化** 分頁。
2. 點右上角的 **+**。
3. 選擇 **一天中的時間**。
4. 時間設為 **早上 5:00**。
5. **重複** 選 **每天**。
6. 選 **立即執行**（不要選「確認後執行」，不然它會等你點確認，什麼都不會刷新）。
7. 點 **下一步**。
8. 選擇 **auto-refresh** 捷徑。
9. 點 **完成**。

早上 5 點排程的注意事項：

- 選一個手機通常在充電、連著 Wi-Fi、回環／VPN 開著的時間。手機整夜都在局域網裡的話，早上 5 點沒問題。
- 每天跑比每週跑穩：簽名有 7 天，就算某天早上失敗（手機關機、沒 Wi-Fi），也還有好幾天緩衝。
- 頭幾天建議保留 **執行時通知**，確認它有觸發，之後可以關掉。捷徑本身也會顯示「續簽完成」通知。
- 偶爾看一眼 **My Apps**。如果天數掉到 3 天以下，立刻手動刷新，並檢查自動化和回環。

## 疑難排解

- **導入後顯示未知的動作** —— 做第二步。每台裝置預期只會遇到一次。
- **「尚未登入」／兩步驟驗證錯誤** —— 打開內建 SideStore 一次，在 **Settings** 重新登入，手動刷新成功後再測試捷徑。
- **只有捷徑刷新失敗、手動刷新正常** —— 確認排程時間回環／VPN 真的開著、手機連著 Wi-Fi，並在手機解鎖時手動跑一次捷徑測試。還是不行，就把自動化改到你正在用手機的時間。
- **早上 5 點什麼都沒發生** —— 檢查自動化是否設為 **每天** 和 **立即執行**，以及當時手機是否開機。
- **天數一直往下掉** —— 自動化沒有成功。先立刻手動刷新，別讓 app 過期，再逐項檢查上面的問題。

## 檔案說明

- `auto-refresh.shortcut` —— 已簽名的捷徑檔，可直接導入。
- `auto-refresh.plist` —— 同一捷徑的 XML 原始碼，方便查看和修改。
