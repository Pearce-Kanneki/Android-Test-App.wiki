# Appium 環境設定

appium官網: https://appium.io/

---

 Appium 是一種開源的自動化測試工具，可以測試Android、iOS和Web，  
 並且支援Python、JavaScript、Java、Ruby、C#、PHP等語言。
 
 測試環境: Mac  
 使用語法: kotlin(實際上會走Java Client跑自動測試)  
 因主要測試對象為Android App，所以不會提及到iOS和Web測試  

---

## 安裝appium

開啟終端機並依序輸入以下指令

```
$ brew install node
$ npm install -g appium 
$ npm install wd
$ appium & 
```
- `brew install node`: 安裝node.js,如果電腦有安裝則看已跳過
- `npm install -g appium`: 安裝appium
- `npm install wd`: 安裝appium client
- `appium & `: 啟動appium

## 環境檢查

查看appium檢查工具
> appium-doctor --version

若有安裝會出現版本號，沒出現的話輸入下面指令安裝
> npm install appium-doctor -g

再來輸入指令檢查Android執行環境
> appium-doctor --android

iOS執行環境檢查指令
>appium-doctor --ios

執行結果(Android):
![Imgur](https://i.imgur.com/EjmDZki.png)

確認哪些尚未設定或安裝，**WARN**項目可忽略。

## 檢查/安裝JAVA和Android SDK

查看目前Java jdk版本
> /usr/libexec/java_home

執行結果:
![Imgur](https://i.imgur.com/lRyHDFF.png) <br>
若沒安裝java則不會出現此路徑 <br>
未安裝可去Java官網下載安裝。


查看Android SDK設定
> echo $ANDROID_HOME

執行結果: <br> 
![Imgur](https://i.imgur.com/geXWDun.png) <br>
若沒安裝或設定Android SDK則不會出現此路徑 <br>
未安裝可去Android Studio裡的SDK Manager裡選擇安裝. 

## 配置JAVA與Android環境變數

1. 在User底下新增環境設定檔
>vim ~/.bash_profile

2. 在檔案裡輸入以下內容
```
export ANDROID_HOME=/Users/{UserName}/Library/Android/sdk
export PATH=$ANDROID_HOME/platform-tool:$PATH
export PATH=$ANDROID_HOME/tools:$PATH

export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk-{version}.jdk/Contents/Home
export PATH=${PATH}$JAVA_HOME/bin
```
**注意**  
裡面內容的{UserName}請輸入自己使用者名稱  
{version}請輸入JAVA版本

內容大概長這個樣子
![Imgur](https://i.imgur.com/9nEsO6S.png)
  ps. 前面2個區塊可以忽視，那是設定flutter環境用的與本次appium環境無關。  

3. 設定完之後儲存離開
4. 最後輸入下面指令執行
> source ~/.bash_profile

ps. 此指令會執行到關機,所以電腦重開機之後需要再次執行此程式，環境才不會跑掉.