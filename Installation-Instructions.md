1. **安裝 Python 和 Selenium**：
- 從官方網站安裝 Python。
- 開啟終端機或命令提示字元並執行：
```bash
pip install selenium
```

2. **下載 Edge WebDriver**：
- 確保 Edge WebDriver 已安裝在系統 PATH 中，或在腳本中指定路徑。

3. **更新憑證**：
- 將腳本中的佔位符替換為您的實際使用者名稱和密碼：
```python
username_input.send_keys("your_username") # 替換為您的使用者名稱
password_input.send_keys("your_password") # 替換為您的密碼
```