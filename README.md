# DeepSeek_aunual_report

用于导出/精简用户与 DeepSeek 的聊天记录，并生成年度报告。

## 使用教程

1. 前往 [DeepSeek 网页版对话](https://chat.deepseek.com/)
2. 点击左上角“打开边栏”图标，依次点击：
   - 用户图标
   - 系统设置
   - 数据管理
   - 导出所有历史对话
   - 导出
   
   等待导出完成并下载压缩包。

3. 前往 [DeepSeek_aunual_report 项目页面](https://blockcarft4979.github.io/DeepSeek_aunual_report/)
4. 拖入或选择下载好的 zip 文件，点击“分析”，等待完成；完成后下载处理后的 txt 文件。
5. 回到 [DeepSeek 网页版对话](https://chat.deepseek.com/)，将导出的文件发给 DeepSeek，并让其生成自己的年度报告。

   参考提示词：
   ```
   为用户生成2026年年度报告html，分页，要符合用户画像
   ```
6. 等待生成完成，点击“预览”即可。

## 注意事项

1. 此项目目前仅支持分析导出格式版本为 3 的 zip 文件。请自行查看下载压缩包中的 `manifest.json` 文件，确认 `export_format_version` 字段是否为 `3`。
2. 本项目分析 zip 文件仅在本地进行，不会上传服务器。
