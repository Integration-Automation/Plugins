# 測試覆蓋度：IDE_Plugins

測量日期：2026-10-28。數字來自這台 Windows 機器上的一次實測，不是估計，也不是只數檔案。

| 項目 | 內容 |
|---|---|
| 直譯器 | 3.14.4 |
| 直譯器說明 | 沒有測試可執行。敘述數用 coverage 的剖析器數，執行到的行數是 0。 |
| 工具 | coverage 7.15.0，`coverage run --branch` |
| 測量範圍 | `languages`、`program_languages` |
| 測試路徑 | 無 |
| 命令 | 沒有測試命令。只數了原始碼敘述。 |
| 敘述覆蓋 | 0.0%（0 / 60） |
| 分支覆蓋 | 0.0%（0 / 69） |
| 測試結果 | 沒有測試可執行。 |
| 耗時 | 0 秒 |

敘述覆蓋是執行到的敘述數除以全部敘述數。分支覆蓋是執行到的分支數除以全部分支數。兩者分開算，沒有把分支混進敘述百分比。

## 這次怎麼量

儲存庫沒有測試。敘述數是 coverage 剖析器數出來的，沒有任何測試執行這些檔案，所以覆蓋度是 0%。

## 未執行的較大檔案

沒有測試，下面這些檔案的敘述一行都沒有跑到。表裡是敘述數較多的檔案。

| 檔案 | 敘述數 |
|---|---:|
| `program_languages/cpp_syntax.py` | 11 |
| `program_languages/c_syntax.py` | 11 |
| `program_languages/java_syntax.py` | 11 |
| `program_languages/go_syntax.py` | 10 |
| `program_languages/rust_syntax.py` | 10 |
| `languages/french.py` | 7 |
