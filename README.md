# 愛在心底口難開

這是一面寫給媽媽的愛心留言板。點開信封可以讀信，信件簿依日期排列。寫信時可以附一張照片，文字和照片草稿會保存在目前的瀏覽器。

## 本機試用

直接用瀏覽器打開 `index.html` 可以本機試用。畫面會顯示三封試讀信，新增或修改的卡片只存於這台裝置。可用「媽媽視角」預覽閱讀畫面。透過網站網址開啟時，卡片會同步至 Firebase 專案 `letters-for-mom` 的台灣區資料庫。

## 發布

1. 建立 Firebase 網頁應用程式，啟用 Authentication 的匿名登入，以及 Cloud Firestore 的預設資料庫。
2. 在專案目錄執行 `firebase deploy --only firestore:rules --project <專案 ID>`，或將 `firestore.rules` 貼到 Firebase 控制台的 Firestore 規則頁發布。
3. 將 Firebase 網頁應用程式的公開設定填入 `index.html` 裡的 `firebaseConfig`。
4. 把程式推送到 GitHub，在儲存庫的 Settings → Pages 選擇從 `main` 的根目錄發布。

## 專屬連結

第一次在網站首頁存信時會建立一面新牆。按「保存我的寫信連結」並加入自己的書籤，換瀏覽器或裝置時也能接續原本的信件。持有寫信連結的人可以管理整面牆。

「分享這張給媽媽」會先打開指定的卡片，「分享愛心牆」會直接顯示整面牆。兩種閱讀連結都能閱讀這面牆的所有信件。請從手機分享選單選 LINE，或複製連結貼到聊天室。
