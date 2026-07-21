# Dashboard 开发使用手册

## 一、开发前准备
- 确保引入本地 echarts.min.js，避免离线环境依赖失效。
- 强制使用 **UTF-8** 编码保存文件，防止中文乱码。

## 二、布局流程
1. **Header**: 使用 init-page-header。
2. **容器**: 选择一种 init-layout 布局模式（如 .layout-side-center-side）。
3. **内容**: 调用 create-kpi-card 填充数据，配合 init-kpi-overlay 突出关键点。

## 三、图表开发 (StandardChart)
使用统一函数：
initStandardChart(id, type, data);
- 	ype 支持: ar, pie, line, adar。
- data 格式: [{name: 'Label', value: 100}, ...]。

## 四、排错指南
- **图表空白？** 检查 chartDom 是否获取成功。
- **布局乱序？** 确认 .main 容器的 Grid 属性是否正确。
- **乱码？** 编辑器保存编码改为 UTF-8。
