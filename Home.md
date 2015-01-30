# Welcome to the MAZU wiki!

MAZU 是具有惡意程式交流分享功能與可彈性擴充模組的惡意程式倉儲。目前仍處於開發階段。

可以視為能夠架設在私有網域內的 HPFriends，但更為強大與彈性。

## 預定功能

- 使用者註冊
- 使用者登入
- 使用者改密碼
- 使用者查看歷史活動
- 上傳惡意程式

    * 上傳 惡意程式 並存在 MongoDB GridFS 中
    * 上傳時會記錄上傳者 ID
    * 可設定分享
    * 可選擇檔案來源

- 自動計算惡意程式的雜湊值

    * MD5
    * SHA1
    * SHA256
    * SHA512
    * SSDEEP

- 自動查詢上傳的惡意程式檔案類型(可彈性擴充查詢模組)

    * File (python-magic)

- 整合VT連結
- 搜尋惡意程式

    * username
    * hashes

- Filter 功能

    * file type
    * username
    * time range

- 下載Malware

    * Malware下載記錄(需有記錄)
    * ZIP下載(避免意外觸發)

- 分享惡意程式至其他 MAZU(可彈性擴充分享模組)
- 接收自其他MAZU分享之惡意程式
- 發佈 Notification

    * 可用於通知惡意程式已接收

- 更新惡意程式資訊

    * 新增
    * 刪除
    * 修改


