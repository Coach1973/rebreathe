《重新呼吸》網頁套件 — 放圖說明（給人看，也給 AI 看）

檔案結構
  index.html    主網頁（雙擊即可用瀏覽器開啟）
  prompts.html  23 張配圖的生圖提示詞清單（有編號、可複製）
  images/       配圖資料夾（目前是空的）

放圖方式（不需要改任何程式碼）
  1. 依 prompts.html 的編號生成圖片。
  2. 把圖片命名為兩位數編號：01.webp、02.webp … 23.webp
     （也接受 .jpg / .jpeg / .png，例如 05.jpg）
  3. 放進 images/ 資料夾，重新整理 index.html，圖片會自動換上。
  4. 沒放圖的位置會顯示暖色漸層佔位，不會破版。

給 AI 的補充
  - index.html 裡每個配圖位置是 <figure data-img="NN">，頁尾腳本會依序嘗試
    images/NN.webp → .jpg → .jpeg → .png，載入成功就顯示。
  - 第 23 張同時是分享縮圖（og:image）。上線後若要讓 LINE / Facebook
    正確顯示縮圖，請把 index.html 第 10 行的 images/23.webp 改成完整網址。
  - 建議圖片寬度 1600px 左右、webp 格式，網頁載入較快。
  - 全頁字級最小 20px，修改文字時請維持這個規則。
