# 数字孪生 /twin/ 版本目录

## twin-2026-06-19.tar.gz
- **版本日期**: 2026-06-19 19:09 (Asia/Shanghai)
- **内容**: 数字孪生完整前端（含 TwinBridge 通信桥）
- **大小**: ~ 632 KB
- **来源**: /app/web/twin/（从 6-09 备份 /app/web.bak/twin/twin-dist 恢复）
- **MD5**: 见 tar 内文件
- **部署位置**: /app/web/twin/
- **nginx 入口**: http://47.97.32.241:8888/twin/

## 部署方法
```bash
cd /app/web
tar xzf /app/web/versions/twin-2026-06-19.tar.gz
nginx -s reload   # 通常不需要 reload
```

## 历史问题
- 6-19 早期部署的 twin/ 残缺（缺 TwinBridge 桥接 JS）
- JS 拿不到 EasyAIoT 的 access_token → 跳 ErrorPage 404
- 6-19 18:53 用 /app/web.bak/twin/twin-dist (6-09 完整版) 覆盖修复
