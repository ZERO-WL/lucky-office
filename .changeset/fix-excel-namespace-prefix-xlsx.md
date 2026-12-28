---
'@lucky-office/excel': patch
---

修复第三方工具（如金山文档）导出的、使用命名空间前缀写法（`<x:workbook>`）的 xlsx 文件解析报错 `Cannot read properties of undefined (reading 'sheets')` 的问题：`readExcelData` 首次解析失败时，自动用 SheetJS 归一化重写为标准 xlsx 后重试解析；归一化时开启 `cellNF`/`cellStyles` 保留数字格式（如百分比、两位小数）与样式信息，避免预览显示原始数值。注意兜底路径会经 SheetJS 重写，背景色/字体等视觉样式与 OLE 附件可能丢失，仅在常规解析彻底失败时触发。
