# customize-agent-corpus

公开招标语料与 Windows 真实导入 CI。**代码主仓库保持私有**（`Pan-jijian/customize-agent`），本仓库只存放确认可公开的招标资料，以及一个用只读 deploy key 拉取私有代码、在 GitHub 托管的 Windows runner 上跑真实导入验证的工作流。

## 内容

- `corpus-luohe-20261209` Release：罗河镇东风村农事服务中心公开招标资料（工程量清单、图纸、补疑等）的 UTF-8 zip。
- `.github/workflows/windows-real-import.yml`：

  - 通过只读 deploy key（`MAIN_REPO_DEPLOY_KEY` secret）checkout 私有主仓库指定 ref；
  - 构建 Windows CAD sidecar 与 PDF native addon；
  - 构建 knowledge dist；
  - 从本仓库 Release 下载语料；
  - 跑 `test/packages/knowledge/realCorpusImport.manual.ts`（真实解析/OCR/切片/SQLite/Lance/检索/删除）；
  - 把 `KB_REAL_IMPORT_RESULT` 写入 job summary 并上传日志 artifact。

## 触发

```bash
gh workflow run "Windows Real Import" \
  --repo Pan-jijian/customize-agent-corpus \
  --ref main \
  -f main_ref=development
```

## 说明

- 本仓库是 public，Actions 分钟免费；工作流只接受 `workflow_dispatch`，不会运行 fork PR 的代码。
- deploy key 只读、只授予私有主仓库的读取权限，可随时在私有仓库 Settings → Deploy keys 撤销。
- 只放确认可公开的招标资料；其他客户资料、内部文档与代码不进入本仓库。
