# @lucky-office/excel

## 0.3.4

### Patch Changes

- [`76defa2`](https://github.com/ZERO-WL/lucky-office/commit/76defa23de516dc2a3a2f8ace107b6ac2508c780) - 修复第三方工具（如金山文档）导出的、使用命名空间前缀写法（`<x:workbook>`）的 xlsx 文件解析报错 `Cannot read properties of undefined (reading 'sheets')` 的问题：`readExcelData` 首次解析失败时，自动用 SheetJS 归一化重写为标准 xlsx 后重试解析；归一化时开启 `cellNF`/`cellStyles` 保留数字格式（如百分比、两位小数）与样式信息，避免预览显示原始数值。注意兜底路径会经 SheetJS 重写，背景色/字体等视觉样式与 OLE 附件可能丢失，仅在常规解析彻底失败时触发。

- Updated dependencies []:
  - @lucky-office/exceljs@0.3.4

## 0.3.3

### Patch Changes

- 修复百分比格式化时未对乘法结果四舍五入导致出现 7.000000000000001% 的问题。

- Updated dependencies []:
  - @lucky-office/exceljs@0.3.3

## 0.3.2

### Patch Changes

- [`ff135e0`](https://github.com/ZERO-WL/lucky-office/commit/ff135e060e5c596df6c5bb04658031f74d18bf19) Thanks [@ZERO-WL](https://github.com/ZERO-WL)! - 修复 Excel 附件操作配置、附件下载、附件首次渲染和公式无缓存结果显示问题。

- Updated dependencies []:
  - @lucky-office/exceljs@0.3.2

## 0.3.1

### Patch Changes

- [`0e5a570`](https://github.com/ZERO-WL/lucky-office/commit/0e5a570764c9f0c5a47c86870ad9ea59bb6209e8) Thanks [@ZERO-WL](https://github.com/ZERO-WL)! - 修复 Excel 图片预览渲染异常，并修复公式单元格结果未按数字格式显示的问题。

- Updated dependencies []:
  - @lucky-office/exceljs@0.3.1

## 0.3.0

### Minor Changes

- [`9183a47`](https://github.com/ZERO-WL/lucky-office/commit/9183a47ae1aa7f5659603d15fed99edd871cdd8a) Thanks [@ZERO-WL](https://github.com/ZERO-WL)! - **ExcelJS 解析阶段鲁棒性 + Excel 渐进式转换可行性验证**

  - `@lucky-office/exceljs`

    - 修复在含"整列范围"数据验证（如 `sqref="A2:A1048576"`）的工作簿上，`xlsx.load()` 长时间卡死或抛出 `RangeError: Too many properties to enumerate` 的问题。
      [`data-validations-xform.js`](core/packages/exceljs/lib/xlsx/xform/sheet/data-validations-xform.js) 在单条 `sqref` 展开 cell 数超过阈值时改为按原 sqref 字符串整体保存，不再逐 cell 落入 `model`。
    - 在 `lib/doc/worksheet.js`、`lib/doc/column.js`、`lib/doc/row.js` 中对 `getColumn` / `Column.fromModel` / `Row.getCellEx` / `Row.eachCell` 增加 Excel 实际列上限（16384）防御，避免跨极大列号时创建/枚举海量对象。
    - 修复点都是"超阈值才生效"的防御性上限，未改变公共 API，对常规文件零影响。

  - `@lucky-office/excel`（vue-excel）

    - 新增可选的 `options.progressive` 渐进式转换路径：先把首屏前 N 行交给 `x-spreadsheet` 渲染，剩余行按批次继续转换并在批次间让出主线程，避免大文件转换阶段阻塞主线程。
    - 默认关闭，未传 `options.progressive` 时行为完全不变。
    - 解析阶段失败时输出包含 `[excel parse]` 前缀的结构化错误日志（`phase / name / message / elapsedMs / bufferLength / stack`），便于区分解析阶段错误与后续转换/渲染阶段错误；保留原 `@error` / Promise reject 行为。

  - `@lucky-office/js-excel`
    - 同步新增 `options.progressive` 渐进式转换路径，参数与回调命名与 vue-excel 对齐。
    - 默认关闭，未传 `options.progressive` 时行为完全不变。

### Patch Changes

- Updated dependencies [[`9183a47`](https://github.com/ZERO-WL/lucky-office/commit/9183a47ae1aa7f5659603d15fed99edd871cdd8a)]:
  - @lucky-office/exceljs@0.3.0

## 0.2.0

### Minor Changes

- [`b4af79c`](https://github.com/ZERO-WL/lucky-office/commit/b4af79cc9ebddffd233c8cc363e21846319c9d89) Thanks [@ZERO-WL](https://github.com/ZERO-WL)! - 首次公开发布：基于 vue-office 二次开发的 Office 文件预览解决方案。

  - 包名命名空间从 `@vue-office/*` 迁移为 `@lucky-office/*`
  - vue-excel 扩展 OLE 附件交互（卡片渲染、选中、拖拽、预览、下载）
  - 新增 `attachment-preview` 事件，便于宿主跳转到本仓库的 docx/pdf/pptx 预览路由
  - 仅支持 Vue 3，构建流水线精简

### Patch Changes

- Updated dependencies [[`b4af79c`](https://github.com/ZERO-WL/lucky-office/commit/b4af79cc9ebddffd233c8cc363e21846319c9d89)]:
  - @lucky-office/exceljs@0.2.0
