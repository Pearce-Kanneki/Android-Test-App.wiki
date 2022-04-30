# Appium 執行測試

假如測試APK時沒有原始碼要如何測試呢？我們可以使用Appium來看Android APK元件屬性，這些屬性會是我們撰寫自動化程式碼UI元件依據。

## Appium Inspector 開啟與設定

開啟Appium Inspector出現下圖畫面
![Imgur](https://i.imgur.com/VBZVymH.png)

注意:
若Appium非2.0版本則必須在紅色框框內輸入`/wd/hub`，2.0版本則是`/`(也可以不輸入)，詳細說明請看[官方說明](https://github.com/appium/appium-inspector#important-migration-notes)  

再來我們需要對右邊的JSON 輸入以下範本(部分內容需使用者修改)  
```json
{
  "platformName": "Android",
  "automationName": "UiAutomator2",
  "autoGrantPermissions": true,
  "deviceName": "{Device_Name}",
  "app": "{APK_path}"
}
```
* platformName: 測試平台，輸入Android就可以了
* automationName: testing framework測試名稱，官方推薦`UiAutomator2`
* autoGrantPermissions: 是否同意系統授權
* deviceName: 手機/模擬器名稱，可以利用adb devices查看
* app: apk放置路徑

輸入後會大概長這個樣子  
![Imgur](https://i.imgur.com/PDKe2Gs.png)  

最後點擊右下角的**Start Session**就能查看元素了  
ps.在點擊之前確認Appium Service和手機/虛擬機是否有啟動。

會後結果:  
![Imgur](https://i.imgur.com/WGlHUOv.png)

## 查看Android UI 元素

### UI介面說明
接下來簡單說明介面有哪些功能
![Imgur](https://i.imgur.com/92gbnPl.png)  

左邊是App上面的畫面(也就是實機畫面)，中間則是畫面的Source Code(未必是工程師寫的Code，像這個專案我是用Jetpack Compose畫出來的與這邊顯示的Code差異很大)，右邊則是被選的元件詳細資料。  

## 撰寫Test Code
