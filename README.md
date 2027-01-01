# 底片相機 (Film Camera)

二十款原創底片風格的網頁相機：即時預覽、左右掃換底片、上下拖調曝光，
可調顆粒、暗角、柔光、美顏與漏光；亦可匯入相片套用同一套效果後匯出。

- 所有處理在本機以 WebGL 完成，不上載相片。
- 預覽、拍攝與匯入匯出共用同一 shader，效果一致。
- 比例：3:4 / 1:1 / 16:9；拍攝以相機原始解像度裁切輸出（上限 4096px）。
- 可加入主畫面（PWA manifest + service worker）。

純靜態網站，無 build step：`index.html` + `manifest.webmanifest` + `icon.svg` + `sw.js`。
