# PDF Label Note

一个本地运行的 PDF 标注工具，支持：

- 在 PDF 页面中框选证据区域
- 按 JSON Schema 层级选择标注字段
- 将标注结果实时组织为结构化 JSON
- 自动调用本地 PaddleOCR 识别框选区域文本
- 导出标注结果与截图

## 项目结构

```text
.
├── backend/
│   ├── paddle_ocr_server.py
│   └── 启动说明.md
├── frontend/
│   ├── index.html
│   └── 教学文档.md
├── json_schema_annotated.jsonc
├── PDF 标注软件.md
└── start_app.sh
```

## 运行环境

- Python 3.10+
- 推荐使用本地虚拟环境或 Conda 环境

## 安装依赖

```bash
pip install -r requirements.txt
```

说明：

- `paddlepaddle` 和 `paddleocr` 首次安装较慢
- 第一次调用 OCR 时，PaddleOCR 可能会下载模型文件到 `backend/.runtime/`

## 启动方式

在项目根目录执行：

```bash
bash start_app.sh
```

启动后：

- 前端地址：`http://127.0.0.1:8080/`
- OCR 接口：`http://127.0.0.1:8765/ocr`

也可以单独启动后端：

```bash
python -m uvicorn backend.paddle_ocr_server:app --host 127.0.0.1 --port 8765
```

## 使用流程

1. 启动前后端服务
2. 浏览器打开前端页面
3. 上传本地 PDF
4. 选择字段标签，或先框选再选标签
5. 在 PDF 页面中拖拽框选区域
6. 系统自动调用本地 OCR，将文本回填到“原文摘录”
7. 修正字段值并保存标注
8. 在 JSON 预览视图检查结果
9. 导出 JSON

## 主要文件

- 前端入口：[frontend/index.html](frontend/index.html)
- 前端教学文档：[frontend/教学文档.md](frontend/%E6%95%99%E5%AD%A6%E6%96%87%E6%A1%A3.md)
- 后端启动说明：[backend/启动说明.md](backend/%E5%90%AF%E5%8A%A8%E8%AF%B4%E6%98%8E.md)

## 注意事项

- 前端建议通过 `http.server` 访问，不建议直接双击 HTML 文件
- `backend/.runtime/` 是本地缓存目录，不建议提交到 Git
- 如果端口被占用，可自定义端口：

```bash
BACKEND_PORT=8865 FRONTEND_PORT=8081 bash start_app.sh
```
