Windows legacy dialog enable: https://www.winhelponline.com/blog/restore-legacy-print-dialog-windows-11/
```
reg add "HKCU\Software\Microsoft\Print\UnifiedPrintDialog" /v "PreferLegacyPrintDialog" /d 1 /t REG_DWORD /f
```