# 

### 找不到字型警告
```
UserWarning: Glyph 21270 (\N{CJK UNIFIED IDEOGRAPH-5316}) missing from font(s) DejaVu Sans.
```
由於 matplotlib 在生成圖片時，使用的字體（如 DejaVu Sans）缺少某些字形，導致無法顯示特定的字符（例如中文字符）。你可以通過指定一個支持中文的字體來解決這個問題。